# 2026-11-29｜归档内容核验与安全预期失败（Artifact Verification & Security XFAIL）

## ① 目标及关联 Hint
关联 HINT-026/027 与宿主经验晋升规范。读取 AGENTS、README、processed、两份宿主规范、026/027、CI、Outbox 与回归测试；登记最高 027。历史 001–023 原文未完整导入，目录枚举未完成，不宣称全量去重。不新增 Hint。
## ② 接口
可信 Actions 元数据 → ZIP 字节 SHA-256 → 环境 JSON 与 JUnit XML → 安全策略门禁 → 人工审核。摘要匹配不等于测试充分，更不等于授权。
## ③ 实际核验与最小实现
Run 45524779377 attempt 1，commit 6df08d39d3cd0806404094d173a2064bef6bd4af。实际下载两个 ZIP 并在独立 Python 环境重新计算摘要、读取 XML/JSON。
| Python | Artifact ID | SHA-256 | tests/pass/xfail |
|---|---|---|---|
|3.10.22|14982001970|c6b28df40897ad8b3787fa7a48bb24b32fa38c3d4bf39839adc9ac34e7447632|131/130/1|
|3.12.16|14980719397|c9fb5366c26270c65d50c0aed36fa6194d9ee2cce2f1d9146cf3f7279a482d78|131/130/1|
两份环境均绑定上述 commit/run/attempt，SQLite 3.46.1；XML failures/errors 均为 0，testcase 数均为 131。唯一 skipped 为 pytest.xfail：tests.test_outbox_receipt_replay_gap::test_same_receipt_id_different_nonce_must_not_authorize_second_operation。
建议新增 framework/agent_core/artifact_gate.py 与 framework/tests/test_artifact_gate.py；本次未写生产代码。最小判定原型（输入须由可信下载适配器提供；非完整解析器）：
```python
import hashlib, hmac
def gate(raw, expected_digest, security_xfails):
    if not hmac.compare_digest("sha256:"+hashlib.sha256(raw).hexdigest(), expected_digest):
        return "blocked", "digest_mismatch"
    if security_xfails:
        return "blocked", "security_xfail"
    return "candidate", "requires_remaining_checks"
```
输入示例 JSON：{"run_id":45524779377,"attempt":1,"security_xfails":1}
输出：{"decision":"blocked","reason":"security_xfail","permissions_added":[]}
配置 YAML：
```yaml
artifact_gate:
  max_zip_bytes: 1048576
  max_uncompressed_bytes: 8388608
  require_exact_commit: true
  allow_security_xfail: false
  auto_promote: false
```
完整实现先校验可信元数据与摘要，再限制 ZIP 大小、成员数量、重复路径及解压大小；不落盘解压，只允许两个预期文件；拒绝畸形 JSON/XML、DTD、计数不一致、重复 testcase、版本/attempt 不匹配；失败或缺证据分别 blocked/unknown，均不晋升。状态 fetched → digest_verified → parsed → policy_blocked/candidate；candidate 仍需独立审核。
## ④ 真实经验
触发：绿色 CI 后核验归档。环境：pytest 8.3.5 配置、Python 两版本。现象：两份 XML 均含一个安全 xfail。根因机制：pytest strict xfail 允许预期失败而不使 CI 失败；当前旧 reconcile 只消费 nonce，不消费 receipt_id，签名 reconcile_signed 是另一入口。替代解释：普通 skip 或偶发失败；XML type 与当前测试源码支持 xfail 解释。证据等级 observed（归档与源码），未独立重跑旧接口。解决：安全 xfail 单独阻塞晋升，下一步统一旧入口身份消费或禁用旧入口，保留迁移测试。适用边界：Node-RED 模拟测试、设备协议回归、技术支持验收；不能推断真实设备已被攻击。
## ⑤ 验收
实际完成两份 ZIP 摘要匹配、环境绑定、XML 数量核验、xfail 识别。待实现 pytest：正确摘要、篡改、缺成员、重复成员、超限、错误 commit、错误 attempt、空测试、计数冲突、普通 skip、security xfail、正常候选；至少12类，安全误晋升0，设备写入0。参考官方接口（本次依据连接器接口说明，未重新在线核验文档版本）：https://docs.github.com/en/rest/actions/artifacts 与 https://docs.pytest.org/en/stable/how-to/skipping.html 。复现：下载上述 ID，sha256sum，使用 zipfile、json、ElementTree 读取两文件；核对 testcase 与 skipped type。
## ⑥ 差异与下一步
昨日仅元数据，今日已核验字节及内容，发现已知安全缺口仍存在。先解决 legacy reconcile，再实施自动门禁；回滚关闭自动晋升、保留人工审核及原始证据，不恢复不安全自动写入。7/30/90 天复查误晋升、重复故障、审核成本；ROI、真实设备影响均 null。未新增 Hint 或修改 processed。
# 平台密钥总金额限制

平台密钥现在支持两种相互独立的累计限制：

- 总额度限制（Token）：按成功请求累计 Token 数判断。
- 总金额限制（USD）：按该密钥累计的 `estimated_cost_usd` 判断。

任一限制达到上限后，该密钥的新网关请求都会返回 HTTP `429`；已经在途的请求允许完成，完成后的实际用量仍会计入统计。两种限制可以同时设置，清空其中一种不会影响另一种。

## 界面操作

在“平台密钥”创建或编辑窗口中，分别填写：

- `总额度限制 (Token，可选)`
- `总金额限制（USD，可选）`

金额限制直接填写美元数值，例如 `10` 表示累计费用达到 `$10.00` 后停止接受新请求。留空表示不启用该项限制。

## RPC 参数

创建平台密钥时使用：

```json
{
  "quotaLimitTokens": 1000000,
  "quotaLimitUsd": 10.0
}
```

编辑平台密钥时，`quotaLimitUsd` 与 `hasQuotaLimitUsd` 遵循和 Token 限额相同的三态语义：未传表示不修改，传入数值表示设置，显式传入 `null` 表示清空。

列表和 Quota RPC 会返回 `quotaLimitUsd`、`remainingUsd`；Quota 概览会返回 `totalLimitUsd` 和 `totalRemainingUsd`。已使用金额仍由现有请求用量统计链路提供。

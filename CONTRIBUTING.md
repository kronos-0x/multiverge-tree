# Contributing to Multiverge Tree

欢迎通过 Issue 或 Pull Request 完善架构规范、补充边界测试基线或优化机读 Schema。

## 提交规范
1. **保持厂商中立**：本仓库为纯架构与契约规范库，提交内容请使用通用角色位，勿硬编码特定供应商模型型号或私有脚本路径。
2. **契约同步**：修改任何协议字段时，请同步更新 `schemas/*.schema.json`、`docs/` 对应章节与 `templates/`。
3. **验收基准**：新增流程门禁或降级路径时，请同步在 `templates/acceptance-checklist.json` 补充可验证的边界测试项。

# 贡献指引

感谢你愿意改进这个项目。以下几条能让协作更顺畅。

## 提交之前

- **不要提交个人数据**：真实的 `token-dashboard.html`、会话日志片段、本地路径（含用户名）、
  资料库节点 ID、API Key 一律不要出现在提交或 Issue / PR 中。
- 本项目 **仅使用 Python 标准库**，请勿引入第三方依赖（保持「拷走即可运行」）。
- 代码需跨平台（Windows / macOS / Linux），路径请用 `pathlib` / `os.path`，不要硬编码盘符。

## 开发流程

1. Fork 本仓库并从 `main` 切出分支：`feat/xxx` 或 `fix/xxx`。
2. 修改后至少做一次语法检查：

   ```bash
   python -m py_compile scripts/gen_dashboard.py
   ```

3. 本地用真实日志跑一遍，确认看板能正常生成（注意：生成物不要提交）：

   ```bash
   python scripts/gen_dashboard.py --out /tmp/token-dashboard.html
   ```

4. 提交信息建议采用 Conventional Commits 风格，例如：
   - `feat: 新增按输出单价排序`
   - `fix: 修复低峰样本不足时曲线断裂处 tooltip 报错`
   - `docs: 补充价格三级回退说明`

5. 发起 Pull Request，描述「改了什么 / 为什么 / 如何验证」。

## 口径类改动请注明依据

涉及计费、倍率、回归口径的改动，请在 PR 中说明数据来源与验证方式（例如某模型的
R²、样本量、与 App 账单的对照），便于复核。

## 许可证

提交即表示你同意以本项目的 MIT 许可证发布你的贡献。衍生自上游的部分请保留版权声明。

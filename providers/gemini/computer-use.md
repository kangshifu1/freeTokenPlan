# Gemini Computer Use Script

[中文](./computer-use.md) | [English](./computer-use.en.md)

适用对象：让 AI 助手或人工操作员按步骤完成注册、创建 key、填入 CC Switch。

## 目标

1. 登录 Google 账号
2. 打开 AI Studio
3. 创建 API Key
4. 记录 key 和建议模型
5. 填写到 `cc-switch-template.json`

## 前置条件

- 已准备可登录的 Google 账号
- 能接收短信或邮箱验证
- 如果遇到风控，人工接管验证码步骤

## 操作脚本

1. 打开 [https://aistudio.google.com/](https://aistudio.google.com/)
2. 如果未登录，点击 `Sign in`
3. 完成 Google 登录和可能出现的二次验证
4. 进入 AI Studio 后，打开 `Get API key` 或 `API keys`
5. 点击 `Create API key`
6. 若页面要求选择 project，优先创建 / 使用 `auth key`；不要依赖不受限制的 `standard key`，因为官方已拒绝这类 key，且长期闲置的同类 key 已自 `2026-05-07` 起被封锁。迁移旧配置时还要确认 key 类型和状态
7. 生成后立即复制 key
8. 本地保存为环境变量名：`GEMINI_API_KEY`
9. 建议默认模型记录为：
   - 优先选择 AI Studio 当前推荐且定价页明确支持 Free tier 的 `Flash` 系列模型；官方当前 Free tier 仅开放部分模型并提供免费输入、输出 token；Gemini 4 不是整体免费，定价页当前明确 `Gemini 4 Carbon` 和 `Gemini 4 Neon` 不在 Free tier，具体模型和调用模式需逐行核对
   - 模板默认值仍保留为已验证过的 `gemini-2.5-flash`，导入前按官方模型页复核
10. 把 key 填入 CC Switch；如走 Gemini 官方 OpenAI compatibility，可记录当前官方兼容端点 `https://generativelanguage.googleapis.com/v1beta/openai/`；如果下游要求完整 Responses API，仍建议先经兼容代理验证

## 人工接管点

- Google 登录验证码
- 账号安全验证
- 地区限制或浏览器风险校验

## 完成后核对

- 是否成功拿到 API key
- 是否记录了创建日期
- 是否按模型和调用模式确认了当前 Free tier；不要把其他模型或付费档的 grounding / Search / Maps 规则当作当前 Free tier 通用配额
- 是否确认 key 类型不是不受限制的 `standard key`，并已核对旧 key 的当前状态

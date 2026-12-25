# 跨 Agent 平台部署、飞书初始化与使用指南（tianxi-prd-grill）

本 Skill 遵循开放的 Agent Skill 标准（`SKILL.md` + `references/*.md`），无内部敏感数据硬编码，可安全克隆至任意设备并复用于 **豆包工作、Codex、天禧、Antigravity**。

---

## 1. 各平台接入与飞书初始化方式

### 豆包工作（Doubao Work · 推荐体验）
- **飞书能力**：天然支持飞书文档检索、读写与授权，无需安装 CLI。
- **安装方式**：
  - 支持 Skill 包导入时，上传打包后的 `tianxi-prd-grill` 文件夹或 ZIP；
  - 指令模式时，复制 `SKILL.md` 正文（去掉顶部 `---` YAML 块）粘贴到自定义指令，并将 `references/` 下的文档挂载为参考知识库。
- **初始化**：首次直接说 `初始化我的 PRD 评审基线`，按引导确认角色、业务线和源文档，即可在飞书生成动态基线活页。

### Codex
- **安装方式**：将 `tianxi-prd-grill/` 目录放到 `~/.codex/skills/tianxi-prd-grill/`（推荐从 GitHub 仓库直接拉取保持多设备同步）。
- **飞书能力准备**：建议同时安装同仓库的 `lark-cli-helper` 技能，完成 `lark-cli` 安装与 `lark-cli auth login` 个人授权。
- **触发方式**：输入 `$tianxi-prd-grill` 或直接说“用 `tianxi-prd-grill` 初始化基线 / 拷问这个 PRD”。

### Antigravity
- **安装方式**：放到工作区 `.agents/skills/tianxi-prd-grill/` 或全局 `~/.agents/skills/tianxi-prd-grill/`。
- **飞书能力准备**：同上，确保本机 `lark-cli auth status` 中 `user` 身份为 `ready`。
- **触发方式**：直接说“初始化我的 PRD 评审基线”或“用 `tianxi-prd-grill` 拷问这个方案”。

### 天禧（Tianxi Agent）
- **安装方式**：支持 Skill 包导入时导入 `tianxi-prd-grill` 文件夹/压缩包；指令模式同豆包工作。
- **飞书能力准备**：若支持 `lark-cli` 或内置飞书连接器，完成一次授权即可自动读取同一份飞书动态基线活页。

---

## 2. 多设备同步最佳实践

1. **静态框架走 Git**：多台电脑通过 `git pull` 同步本 Skill 目录；
2. **动态基线走飞书**：所有设备共同绑定同一份飞书《动态评审基线与红线活页》——**一处更新，全端生效**；
3. **本机 Profile 不入库**：终端型 Agent 的私有配置文件 `~/.tianxi-prd-grill/profile.json` 仅存本机，切勿提交到任何 Git 仓库。

---

## 3. 快捷控制口令

- `初始化我的 PRD 评审基线`：执行 3 步飞书初始化（`init`）
- `刷新基线`：对比飞书源文档增量变动并更新活页（`refresh`）
- `跳过`：跳过当前题，记为待讨论缺口
- `直接出结论`：立即收敛输出《PRD 评审收敛纪要》
- `切温和模式`：从犀利双视角切换为温和结构化共创模式

---

## 4. 开箱测试 Prompt 示例

**示例 1（首次初始化）**：
> 用 `tianxi-prd-grill` 帮我初始化我的 PRD 评审基线，请先检查飞书连接能力，再带我完成角色、业务和源文档初始化。

**示例 2（评审完整 PRD）**：
> 用 `tianxi-prd-grill` 评审这份 PRD。先拉取我飞书里的动态评审基线与红线活页，再从最致命的软肋开始一次只问我 1 题：
> `[粘贴 PRD 内容或附上文档路径]`

**示例 3（每周定时刷新）**：
> 运行 `tianxi-prd-grill` 的 `refresh` 流程：检查飞书动态基线活页索引的源文档本周更新，输出变更摘要并增量同步回活页。

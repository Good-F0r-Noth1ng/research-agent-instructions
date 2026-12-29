# Research Agent Instructions

[English](#english) · [简体中文](#简体中文)

## English

Two configurable sets of user instructions for AI-assisted research and engineering, intended for Codex and Dot respectively, with support for ordinary tasks as well. Both emphasize reliable evidence, a clear task scope, proportionate verification, and useful handoffs. They preserve the depth needed for complex research and keep routine tasks straightforward.

### Usage

- [AGENTS.md](AGENTS.md): Codex project or personal instructions. Place the file in the root of the target project, or merge the relevant parts into your personal AGENTS.md. Integrate it with existing instructions rather than overwriting them.
- [DOT-INSTRUCTIONS.md](DOT-INSTRUCTIONS.md): Dot custom instructions. Manually add the applicable text to your Dot's custom instructions and adapt it to your workflow. This file is not intended to serve as Codex's automatically loaded project instructions.

The files can be used independently. The Dot version adds preferences for model and reasoning settings, internal subagent delegation, a shared workspace, and execution mode. Its default preference is not to automatically start Work or Codex tasks, so delegation can be chosen based on the task.

### Personal configuration

Both files have editable defaults for language, domain, tools, and response style. The Dot version also has configurable model and delegation preferences; availability depends on the actual capabilities of the platform and account. Example paths are not actual vault locations or access permissions. If you want to use a knowledge base, enter the actual path or accessible link to your authorized vault, or leave the field blank. Configure the shared workspace to match your own environment. Keep real private paths in your local personal configuration only, and do not commit them to a public repository.

On usage limits: OpenAI's [Dot guide](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) explains that, on ChatGPT Plus, Work or Codex tasks started by Dot count toward the corresponding tools' usage limits. Keeping suitable tasks within Dot can avoid unnecessary delegation and related usage. Dot also has its own work limits. This preference does not guarantee independent limits or zero shared usage, and does not alter platform limits. Refer to your account and the latest official policy.

### Optional companion: Knowledge vault framework

For a reusable, source-traceable research and engineering knowledge base, consider [Obsidian Vault Framework](https://github.com/Good-F0r-Noth1ng/obsidian-vault-framework). It provides a vault structure, note templates, source and evidence management workflows, and optional Codex skills. Create your own private vault and set its location in the local instructions. This project can be used independently and does not require that framework or its skills.

### License

This repository is licensed under the MIT + NO CLAUDE License (MITNC-1.0). See the complete [LICENSE](LICENSE) for permissions, restrictions, and obligations. It is distinct from the standard MIT license.

## 简体中文

面向理工科科研与工程实践的两套可配置 AI 助手用户指令，分别用于 Codex 和 Dot，也适用于一般事务。两份指令强调可靠的证据、明确的任务范围、与风险相称的验证及有效的协作交接；复杂科研工作保留必要深度，简单任务直接完成。

### 使用

- [AGENTS.md](AGENTS.md)：用于 Codex 的项目或个人指令。可将文件放在目标项目根目录，或将适用内容合并至个人 AGENTS.md。已有规则时按需合并，不直接覆盖个人配置。
- [DOT-INSTRUCTIONS.md](DOT-INSTRUCTIONS.md)：用于 Dot 的自定义指令。将其中适用内容手动填入 Dot 的自定义指令设置，并按实际使用方式调整。此文件不是 Codex 项目的自动加载规则。

两个文件均可独立使用。Dot 版本额外提供模型与推理设置、内部子代理分工、共享工作区及执行方式的偏好。其默认设置不自动启动 Work/Codex，便于根据任务需要决定是否转交。

### 个人配置

两份文件顶部均预填了语言、专业场景、技术栈和表达方式，可按个人需要修改或清空。Dot 版本的模型与分工配置也可修改；模型和子代理是否可用取决于平台及账户实际支持的能力。示例路径不是实际知识库或授权；启用知识库参考时请填写自己已获访问权限的知识库真实位置（本地路径或可访问链接），不需要时留空。共享工作区同样按自己的环境配置。真实私人路径仅填写在本地个人配置中，不提交至公开仓库。

关于额度：OpenAI 的 [Dot 使用说明](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) 指出，ChatGPT Plus 用户的 Dot 启动 Work 或 Codex 任务会计入相应工具的用量限额。将能够在 Dot 内完成的任务留在 Dot，避免不必要的外部委派，可减少这类额度占用；Dot 自身也有工作量上限。此偏好不保证额度独立或不消耗共享额度，不改变平台实际限制，具体以账户和最新官方政策为准。

### 可选配套：知识库框架

如果希望建立可追溯、可复用的科研与工程知识库，可以搭配 [Obsidian Vault Framework](https://github.com/Good-F0r-Noth1ng/obsidian-vault-framework)。该框架提供知识库结构、笔记模板、原始资料及证据管理流程与可选 Codex 技能。建立自己的私有知识库后，在指令的个人配置中填写其位置即可。本项目可独立使用，不依赖该框架，也不要求安装其技能。

### 许可

本仓库采用 MIT + NO CLAUDE License（MITNC-1.0）。具体授权、限制及义务以 [LICENSE](LICENSE) 的完整文本为准。该许可不同于标准 MIT 许可。

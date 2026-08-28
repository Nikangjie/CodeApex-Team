# CodeApex Agent 编程任务调度台

CodeApex 是一个本地优先的 AI 编程 Agent 工作台。它把自然语言任务、隔离 worktree、多轮工具调用、验证修复、审批、隐私控制和交付审查串成一条可追溯的本地流程。

项目主页：[CodeApex-Team](https://github.com/Nikangjie/CodeApex-Team) · 技术文章：[倪康杰博客](https://nikangjienkj.top/posts)

## 当前状态

项目处于持续开发和内部验证阶段，不应把当前仓库当作已经完成安全认证的生产发行版。发布前必须在隔离环境中完成依赖、隐私、打包和真实任务闭环验证。

## 核心能力

- 在本地 Git 仓库中创建独立任务、branch 和 worktree。
- 由模型根据真实工具结果推进搜索、读取、编辑、命令验证和修复。
- 对路径、命令、权限、审批、幂等、取消、恢复和 token 预算实施 Runtime 约束。
- 将任务时间线、验证结果、Diff、Quality Gate、Delivery Score 和 Proof Pack 保存为可复查证据。
- 通过 Windows DPAPI 保存模型 API Key，普通日志和交付证据不保存密钥明文。
- Python Agent 与 Rust/Tauri 桌面端分离，前端通过严格 IPC 契约通信。

## 技术栈

| 层 | 技术 |
| --- | --- |
| 桌面端 | React 18、TypeScript、Vite、Tauri 2 |
| 本地后端 | Rust、SQLite、Tokio |
| Agent | Python 3.11+、FastAPI、LangGraph、Pydantic |
| 工具与交付 | Git worktree、结构化文件编辑、验证命令、隐私账本、Proof Pack |

## 目录

```text
apps/desktop/              React 前端与 Rust/Tauri 本地后端
agent/                     Python Agent 服务
contracts/                 前端、Rust、Agent 共享契约
database/                  SQLite migrations
config/                    默认策略和命令风险配置
docs/                      架构、设计和验收文档
tests/                     架构、契约、前端和发布检查
```

## 本地开发

要求：Node.js 22+、npm 10+、Rust stable、Python 3.11+。

```powershell
npm ci
python -m pip install -e ".\agent[dev]"
npm run check
npm run build:desktop
python -m pytest -q
cargo check --manifest-path apps/desktop/src-tauri/Cargo.toml
```

构建 Windows Agent 运行时：

```powershell
npm run build:agent-runtime
```

该命令需要 Agent 虚拟环境中已安装 PyInstaller。生成的 `output/`、`target/`、本地数据库、截图和临时上下文均被 `.gitignore` 忽略，不应提交到仓库。

## 配置与兼容性

对外产品名、包名、图标和 IPC 事件统一使用 `CodeApex`。为兼容旧安装，运行时仍接受 `CODEMAX_*` 环境变量、`.codemax` 数据目录、`com.codemax.agent-task-console` application identifier，以及旧的 `secret://codemax/...` 密钥引用。这些是历史兼容接口，不是对外品牌。

模型 API Key 只应通过应用设置或本地环境变量注入，禁止写入源码、Issue、日志、截图和 Proof Pack。提交前请检查：

```powershell
git diff --check
npm audit --audit-level=high
```

## 安全

请先阅读 [SECURITY.md](SECURITY.md)。不要在公开 Issue 中粘贴密钥、个人信息、私有仓库内容或完整日志。发现安全问题请使用 GitHub 私密漏洞报告，不要公开披露可利用细节。

## 项目边界

- 当前版本不自动推送远程仓库、不自动创建 PR，也不绕过审批合并代码。
- 大日志、Diff、截图和临时上下文只写入可配置文件系统目录，SQLite 仅保存索引和元数据。
- 任何“零漏洞”表述都必须以具体扫描工具、版本和扫描时间为准；未扫描的依赖或历史提交不能宣称已验证。

## 许可证

仓库当前未附带开源许可证。除非另行声明，公开可见不等于授予复制、修改或商业使用权。

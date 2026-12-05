# gh-auto-bot

[![Automatically reply to issues](https://github.com/Zhischooler/gh-auto-bot/actions/workflows/issue-auto-reply.yml/badge.svg)](https://github.com/Zhischooler/gh-auto-bot/actions/workflows/issue-auto-reply.yml)

面向 GitHub 项目的自动化工具集。自动回复 Issue 是当前的一个起点，后续会逐步扩展到更多仓库协作、维护和工作流自动化场景。

## 项目目标

把重复、可标准化的 GitHub 操作交给自动化处理，同时保留清晰的权限边界和可维护的配置方式。

项目将逐步探索以下方向：

- Issue 自动回复、分类、标签和信息收集
- Pull Request 检查、提醒和辅助处理
- 仓库健康检查与维护任务
- 定时任务、跨仓库通知和项目协作
- 可复用的 Actions workflow、模板和配置
- 根据实际需求扩展更多自动化能力

以上是项目的规划方向，不代表这些功能都已实现。

## 当前进展

目前已开始实现：**新建 Issue 时自动发表评论**。

当仓库收到新 Issue，GitHub Actions 会触发 workflow，并尝试使用 GitHub App 的身份发布回复。后续可以根据项目需要，把回复内容改成模板、按标签或问题类型定制，或将自动化拆分为独立模块。

## GitHub App 配置

当前 workflow 使用 GitHub App 安装令牌发表评论。配置前请确认：

1. GitHub App 已安装到目标仓库。
2. App 对目标仓库具有 **Issues: Read and write** 权限。
3. 仓库 Actions 配置中提供 App ID 和私钥。

在 **Settings → Secrets and variables → Actions** 中配置：

- `APP_ID`：GitHub App 的 App ID。可将其添加为 Actions **Variable**，workflow 中通过 `${{ vars.APP_ID }}` 读取；若配置为 Secret，则使用 `${{ secrets.APP_ID }}`。
- `APP_PRIVATE_KEY`：GitHub App 生成的 `.pem` 私钥完整内容，作为 Actions **Secret** 保存。

不要把私钥提交到仓库或粘贴到 Issue、PR、日志和聊天中。

## Workflow

Issue 自动回复 workflow 位于：

```text
.github/workflows/issue-auto-reply.yml
```

主要步骤：

1. 监听新建的 Issue。
2. 使用 `actions/create-github-app-token` 创建当前仓库的安装令牌。
3. 使用 `actions/github-script` 发布 Issue 评论。

新增其他项目或自动化功能时，建议将功能拆分成独立 workflow，并只授予所需的最小权限。

## 排查问题

### `Input required and not supplied: app-id`

Action 没有读到 App ID。检查变量或 Secret 的名称，以及 workflow 使用的表达式是否一致：

```yaml
app-id: ${{ vars.APP_ID }}
```

若 `APP_ID` 保存为 Secret，则改为：

```yaml
app-id: ${{ secrets.APP_ID }}
```

### `Input required and not supplied: private-key`

检查仓库 Actions Secrets 中是否存在 `APP_PRIVATE_KEY`，并确认 Secret 内容是完整的私钥文件。

### 获取安装信息时返回 `404 Not Found`

通常是 App 没有安装到当前仓库，或安装范围不包含该仓库。请在 GitHub App 的 **Install App** 页面检查安装账号和仓库范围。

## 安全与权限

- 只授予 GitHub App 和 workflow 完成任务所需的最小权限。
- 私钥等凭据应保存在 GitHub Actions Secrets 中。
- 定期检查 App 的安装仓库、权限和密钥有效性。
- 自动回复和其他自动化行为应避免泄露敏感信息或执行未授权操作。

## 参与和扩展

欢迎围绕实际使用场景扩展项目。新增功能时，请尽量说明：

- 功能解决的问题和触发条件
- 需要的 GitHub 权限及原因
- 必需的 Secrets 或 Variables
- 如何验证功能是否正常
- 失败时如何排查，以及可能影响的仓库范围

## License

本项目采用 [GNU General Public License v3.0](LICENSE)。

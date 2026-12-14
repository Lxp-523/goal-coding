# Goal Coding

[English](README.md) · [使用示例](examples/) · [测试场景](evals/scenarios.md) · [版本记录](CHANGELOG.md)

用一句话描述你希望达到的结果。`goal-coding` 指导编程助手查清现状、确认验收条件、完成必要的改动，并说明哪些结果已经验证。

> 我希望门店开单时间缩短一半，必须保留收货地址复核。

助手应先测量从录入到确认成功的全程耗时，再定位慢在哪一步。修改后，用相同条件复测。即使接口快了一倍，也不能据此认定开单耗时已经减半。

## 快速使用

1. 选择下方的一种方式安装。在目标项目中新建会话。
2. 选择 `goal-coding`，输入期望结果和必须遵守的约束。
3. 只想分析时直接说明，例如“帮我查明为什么导出时漏掉最后一页，只解释原因，先别改代码”。

能从项目中查清的事实由助手调查。影响业务结果的决定由你确认。明确要求实现时，助手应继续做到验收。发布、删除数据、变更生产环境等操作仍须获得相应授权。

## 安装

从 **Releases → Assets** 下载 `goal-coding-v0.1.0.zip`。GitHub 自动生成的源码包用于开发。支持上传的客户端直接导入技能 ZIP；按目录安装的客户端需要解压，并保留完整的 `goal-coding` 文件夹。核对入口为 `goal-coding/SKILL.md`，不要多套一层目录。

也可用 [Skills CLI](https://skills.sh/docs/cli) 安装。将 `OWNER` 替换为该仓库所属的 GitHub 用户名或组织名，再按提示选择客户端。

```text
npx skills add OWNER/goal-coding --skill goal-coding
```

在下载的仓库根目录内可用 `npx skills add . --skill goal-coding`。手动安装技能不需要 Node.js 或其他技能。

### WorkBuddy

1. 打开 **专家·技能·连接器**，选择 **技能**。
2. 选择 **添加技能 → 上传技能**，上传完整的技能 ZIP。
3. 在 **已安装** 中确认 `goal-coding` 已启用。在新建本地任务的技能菜单中选择它。

### DeepSeek Harness（DSH）

将 `goal-coding` 放入 `~/.dsh/skills/` 或项目根目录下的 `.dsh/skills/`。在新会话中从 `/` 菜单选择技能，支持斜杠指令时可输入 `/goal-coding`。默认本地配置也可以与 Codex 共用 `.agents/skills/`。

### 其他客户端

- **Codex**：使用 `~/.agents/skills/` 或项目的 `.agents/skills/`。从技能列表选择。CLI 或 IDE 扩展可用 `$goal-coding` 或 `/skills`。
- **Claude Code**：使用 `~/.claude/skills/` 或项目的 `.claude/skills/`。输入 `/goal-coding`。
- **Claude 桌面版和网页版**：若账号支持自定义技能，启用代码执行和文件创建。在 **Skills** 中选择 **Upload a skill**，上传并启用技能 ZIP。上传技能不会授予本地仓库访问权限。
- **Cursor**：使用 `~/.cursor/skills/` 或项目的 `.cursor/skills/`。在 Agent 对话中输入 `/goal-coding`。

同一客户端只保留一个生效的同名版本。远程使用时先确认由哪一端加载技能。以上是适配说明，实际支持取决于客户端版本、组织策略和可用工具。各客户端的实测结果需要分别记录。

## 只读检查

选中技能后，只发送下面这段话：

> 使用 goal-coding，只检查技能加载。请读出入口的第二个二级标题，再读取包内 references/verification.md，列出它的全部二级标题。只读这两个文件，不运行项目，不修改文件。读不到就说明缺哪一个，不要猜。

入口应返回“按当前环境执行”。参考文件应依次返回“根据风险选验证方法”“证据适用范围”“交付检查”。检查工具记录，确认两个文件来自同一份安装。此检查只能确认资源可读，不能证明项目可以运行。

## 用例与常见问题

[技能入口](SKILL.md) 按任务读取[专项方法](references/)和[模板](assets/)。示例包括[新增搜索](examples/new-feature.md)、[导出漏单](examples/bug-fix.md)、[开单提速](examples/optimization.md)和[中断恢复](examples/complex-task.md)。

- **需要单独运行服务吗？** 不需要。模型、读写权限和运行环境由客户端提供。
- **换会话可以接着做吗？** 提供已有计划或交接记录。不要假定新会话能自动看到旧记录。
- **如何判断技能表现？** 用独立会话执行[测试场景](evals/scenarios.md)，再按[判定标准](evals/criteria.md)核对。静态校验不能证明模型实际行为。

校验和发布方式见[贡献指南](CONTRIBUTING.md)。采用 [MIT 许可证](LICENSE)。部分方法参考 Matt Pocock 的工程技能和 DietrichGebert 的 Ponytail，详见[第三方声明](THIRD_PARTY_NOTICES.md)。

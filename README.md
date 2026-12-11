# Workbench Builder

[中文说明](#中文)

Build a personal dashboard with AI. Quick setup starts with Today and Tasks. Add any number of built-in or custom modules, such as Class Schedule and Pet Care.

The dashboard uses the language of your setup request by default. Write in English for an English dashboard or in Chinese for a Chinese dashboard. You can also specify which language to use.

Choose top navigation or a left sidebar, and pick a theme color or provide your own. Both can be changed later in Settings.

## Quick start

1. [Download `workbench-builder.skill`](https://github.com/taomatoi/workbench-builder/releases/latest/download/workbench-builder.skill) and import it into an AI tool that supports custom skills. You can also open the file as a ZIP archive and give `workbench-builder/SKILL.md` to an AI tool that can read files and build web pages.
2. Copy the prompt below and swap in the modules you want.

   > Use Workbench Builder's quick setup to build a dashboard with Today, Tasks, Class Schedule, and a custom Pet Care module for medication and vet visits. Use fictional data. Show me how to open the dashboard and where to export and restore backups.

3. Open the dashboard, add a task, and mark it complete. Refresh the page to check that it still shows as complete.

To start with your own schedule and tasks, ask the AI to use the full setup flow. You'll choose your modules and review layout previews before the dashboard is built.

The skill package structure has been checked. Platform import and end-to-end setup have yet to be verified.

## 中文

把今天要做的事和常看的记录放在一个页面。快速搭建默认包含「今日＋任务」，也可以一次加多个预设或自定义模块，比如课表和「宠物照护」。

默认使用你发出搭建请求的语言。用英文发消息，工作台就用英文；用中文发消息，工作台就用中文。你也可以明确指定界面语言。

导航可以选顶部横排或左侧竖排，主题可以选预设色或自定义颜色。搭好后，两项都能在设置里修改。

### 快速开始

1. 如果你的 AI 工具支持导入自定义 Skill，可以[下载 `workbench-builder.skill`](https://github.com/taomatoi/workbench-builder/releases/latest/download/workbench-builder.skill) 并导入。也可以把它当作 ZIP 解压，取出 `workbench-builder/SKILL.md`，上传给能读取文件并生成网页的 AI 工具。
2. 复制这句话，把示例里的课表和宠物照护换成你想要的模块。

   > 请按 workbench-builder 的快速搭建流程，用虚构示例数据帮我搭一个「今日＋任务＋课表＋宠物照护（记录喂药和复诊）」工作台。搭好后告诉我怎么打开，以及在哪里导出和恢复备份。

3. 打开生成的工作台，新建一条任务并点完成。刷新页面，确认完成状态仍在。

想从自己的日程和任务开始，可以对 AI 说「按完整流程帮我搭一个个人工作台」，然后选择模块和页面预览。

这份文件是搭建指南，需要由能生成网页的 AI 工具运行。当前版本已检查文件包结构，尚未完成任何平台的导入和端到端搭建测试。

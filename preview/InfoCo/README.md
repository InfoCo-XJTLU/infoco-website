# InfoCo 官网改版 · 前端对接清单

**2026-12-19 · 团队预览**　新版已完成 8 张英文页面的视觉与交互实现，尚未接入正式工程。建议先用 Events 验证接入方式，再决定其他页面如何迁移。

**查看预览**　完整解压后用浏览器打开 `index.html`。可直接打开 `events.html` 对照活动筛选和详情。请保留 `games/match3/Gems.html` 的相对路径，Gem Matrix 点击 Load game 后才加载该文件。

## 第一次沟通要定下的事

| 议题 | 希望双方确认的结果 |
| --- | --- |
| 工程与分工 | 当前维护的仓库、分支和本地启动方式。交付独立 HTML，还是把界面整合进现有 React 组件？谁负责合入和评审？ |
| 内容来源 | 活动与作品由哪个文件或服务维护？若已有 API，请提供相关文档或一条脱敏的返回样例。若沿用内容文件，确认英文文案和活动状态由谁更新。 |
| 招新 | 下一轮是线下指引、外部表单，还是已有的站内流程？确认开放和截止时前端应显示的文案及入口。目前 Join 只显示待公布。 |
| 联调 | 选一个开发分支或测试地址，约定由谁提供样例、谁接入页面、谁检查桌面和手机效果。 |

## 建议先用 Events 联调

本地参照版本为 `InfoCo-XJTLU/infoco-website` 的 `d0b76f7`，使用 React、TypeScript 和 Vinext。首页及活动页从 `app/content.ts` 读取活动，其中一部分来自 `app/lib/event-data.mjs`。请以团队当前维护版本为准。

新版 Events 的 6 个活动标识均与原站的 `slug` 对应。首页选取其中 4 项。建议共用活动标识、日期和状态，分别保留首页短文与详情页介绍。

| 样例 | 本地原站 | 新版预览 | 联调要点 |
| --- | --- | --- | --- |
| `new-member-open-house` | `upcoming` | Past · 2026-09-02 | 确认归档规则，首页与 Events 显示一致。 |
| `all-members-meeting` | `upcoming` | Past · 2026-09-13 | 核对状态由编辑维护还是按日期计算。 |
| `python-programming-starter` | 时间待确认 | Planned · Date TBA | 用测试日期替换待定值，检查两页是否同步更新。 |

**首轮验收**　接入一条测试数据后，在同一处修改日期，按项目正常流程刷新或重新构建。首页和 Events 应同步显示，切换 Planned 与 Past 后分类正确。从开放日进入 Join 再返回，应保留筛选、已展开的活动和阅读位置。

## 后续接入参考

| 原站路径 | 新版文件或位置 |
| --- | --- |
| `/`、`/about`、`/join` | `index.html`、`about.html`、`join.html` |
| `/projects`、`/events`、`/games` | `projects.html`、`events.html`、`games.html` |
| `/events/new-member-open-house`、`/events/game-development-starter`、`/events/apex-arena` | `events.html#<slug>` 对应详情。需约定旧链接保留或跳转方式。 |
| `/games/infoco-exe`、`/games/match3` | `signal-route.html`、`gem-matrix.html`。在 HTTPS 测试环境检查游戏加载、触控与声音。 |
| `/games/quick-quiz` | 限时活动已结束，新版未迁移，旧入口去向待定。 |

作品页的 3 个标识与原站一致。核对作品时分别检查开发状态 `status` 和是否开放协作 `collaborators`，两者在界面上独立显示。

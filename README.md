# QiuSphere 技术资源聚合导航

QiuSphere 是一个面向中文互联网技术爱好者、内容创作者以及信息检索人员的垂直领域资源导航与聚合系统。项目定位为轻量级、可自托管的网址导航与信息分类平台，主要解决特定领域信息分散、优质资源难以快速定位、站点可用性监测困难等问题。通过结构化的分类体系与简洁的呈现方式，帮助用户在海量网络信息中高效筛选出高价值内容，降低信息获取的时间成本。

项目本身不存储任何第三方内容，仅提供元数据索引与链接跳转功能，所有资源指向均依赖用户提交或社区维护的公开数据。QiuSphere 适用于个人站长部署为私有导航页，也可作为小型团队内部的知识管理入口。

## 功能概览

- **多级分类索引**：支持无限层级的目录结构，允许管理员自定义分类名称与排序，便于按主题、区域或用途组织资源。

- **链接状态巡检**：内置基于 HTTP 请求的链接可用性检测模块，可定期检查已收录站点的响应状态，并在前端界面以图标或颜色标识异常。

- **用户提交与审核**：开放访客提交新资源链接的功能，提交后进入后台审核队列，管理员可决定是否采纳并分配分类。

- **全文检索**：基于标题、描述、关键词和分类路径构建轻量级全文索引，支持布尔运算与模糊匹配，提升查找效率。

- **导入与导出**：提供 JSON / CSV 格式的批量导入导出接口，便于数据迁移、备份或与其他导航系统交换数据。

- **响应式布局**：前端采用 CSS Grid 与 Flexbox 混合布局，适配桌面、平板和移动设备，保证在不同屏幕尺寸下的可用性。

- **暗色主题切换**：内置浅色与深色两套视觉方案，跟随系统偏好或由用户手动切换，减少长时间使用的视觉疲劳。

- **访问统计看板**：为管理员提供简单的点击量统计与来源分析，展示热门资源与活跃分类，辅助内容优化决策。

## 应用场景

**个人技术博客聚合**：技术作者可将自己关注的同行博客、文档站点、代码仓库统一收录至 QiuSphere，按编程语言或技术栈分类，形成个人专属的学习入口，避免每次重复搜索。

**社区资源共建**：技术社区或论坛运营方可部署 QiuSphere 作为官方资源推荐页，鼓励成员提交优质外链，经审核后公示，增强社区凝聚力并降低新人上手门槛。

**企业内部工具导航**：中小型研发团队可使用 QiuSphere 整理内部系统（GitLab、Jenkins、Confluence）、云服务控制台、测试环境地址等，统一入口并标注负责人，减少内部沟通成本。

**离线文档辅助索引**：对于拥有大量本地文档或静态站点的用户，可将 QiuSphere 部署在内网，指向内部 IP 或主机名，构建私有的信息门户，无需依赖公网访问。

## 快速开始

以下步骤适用于 Linux / macOS / Windows WSL 环境，确保已安装 Git、Node.js（v18 或以上）和 npm。

```bash
# 1. 克隆代码仓库
git clone https://github.com/qiuteam/qiusphere.git
cd qiusphere

# 2. 安装项目依赖
npm install

# 3. 启动开发服务器（默认监听 http://localhost:3000）
npm run dev
```

生产环境部署建议使用 `npm run build` 构建静态文件，然后通过 Nginx 或 Caddy 托管 `dist` 目录。若使用 Docker，可执行 `docker build -t qiusphere . && docker run -p 80:80 qiusphere`。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Node.js | v18.0.0 或更高 | 运行时环境，用于执行构建脚本和开发服务器 |
| npm | v9.0.0 或更高 | 包管理器，用于安装项目依赖 |
| Git | v2.25.0 或更高 | 版本控制工具，用于克隆仓库和管理补丁 |
| SQLite3 | 系统自带或由 Node 驱动 | 默认数据库引擎，存储分类、链接和审核数据，无需额外安装 |
| 现代浏览器 | 最近两个主要版本 | 前端运行环境，支持 ES6+ 和 CSS Grid |
| 可选：Redis | v6.0 或更高 | 若启用缓存或会话持久化，需要额外配置 Redis 服务 |
| 可选：Nginx | v1.18 或更高 | 生产环境推荐反向代理，用于处理静态资源缓存和 HTTPS 终结 |

## 文档导航

| 层面 | 目录/文档 | 回答的问题 |
|------|----------|-----------|
| 用户指南 | `docs/user-guide.md` | 如何浏览分类、添加个人书签、提交新资源链接以及切换主题 |
| 管理员手册 | `docs/admin-handbook.md` | 如何管理分类、审核提交、配置巡检策略以及查看统计看板 |
| 开发文档 | `docs/developer-guide.md` | 项目目录结构、核心模块说明、API 设计规范以及如何扩展新功能 |
| 部署运维 | `docs/deployment.md` | 生产环境构建、Nginx 配置示例、Docker 部署步骤以及数据备份方案 |
| 设计理念 | `docs/design-philosophy.md` | 项目架构决策、技术选型理由、性能优化策略及未来演进方向 |
| API 参考 | `docs/api-reference.md` | 所有后端接口的请求方法、参数说明、返回示例及错误码定义 |

## 资源列表

以下为 QiuSphere 项目初期收录的部分公开资源链接，按类别整理。所有链接均来自用户原始数据，未做任何修改。

**体育资讯与综合门户**

kanqiubaowang.asia

kanqiubaoguanfang.asia

qiutianxia.asia

qiutianxiaguanwang.asia

qiutianxiaguanfang.asia

weiliangtiyu.asia

9qiutiyuguanwang.asia

qiushijie.asia

## 项目结构

```
qiusphere/
├── backend/                      # 后端服务代码
│   ├── src/
│   │   ├── controllers/          # 请求控制器，处理分类、链接、审核等业务逻辑
│   │   ├── models/               # 数据模型定义（SQLite 表结构映射）
│   │   ├── routes/               # RESTful API 路由注册与中间件配置
│   │   ├── services/             # 核心服务层，包含巡检、统计、导入导出等模块
│   │   └── utils/                # 通用工具函数（日志、加密、验证）
│   └── tests/                    # 后端单元测试与集成测试用例
├── frontend/                     # 前端单页应用代码
│   ├── public/                   # 静态资源（favicon、manifest、robots.txt）
│   ├── src/
│   │   ├── components/           # Vue/React 组件库（分类树、链接卡片、搜索栏）
│   │   ├── composables/          # 可复用的组合式函数（主题切换、请求封装）
│   │   ├── stores/               # 状态管理（分类数据、用户偏好、通知）
│   │   ├── styles/               # 全局样式变量与主题定义（浅色/暗色）
│   │   └── views/                # 页面级组件（首页、审核面板、统计看板）
│   └── tests/                    # 前端组件测试与端到端测试
├── docs/                         # 完整项目文档（用户、管理、开发、部署）
├── scripts/                      # 运维辅助脚本（数据库迁移、种子数据、备份）
├── docker/                       # Docker 构建上下文（Dockerfile、docker-compose）
├── config/                       # 环境配置文件（开发、测试、生产）
├── .github/                      # GitHub 工作流配置（CI/CD、Issue 模板）
├── LICENSE                       # MIT 许可证文件
├── README.md                     # 项目说明文档（当前文件）
├── package.json                  # 项目依赖与脚本定义
└── vite.config.js                # 前端构建工具配置（Vite）
```

## 贡献指南

QiuSphere 欢迎社区贡献，无论您是报告问题、提交代码还是完善文档，都请遵循以下流程：

1. **查找或创建议题**：在 GitHub Issues 中搜索现有议题，若未找到重复内容，请创建新议题并详细描述您要解决的问题或建议的新功能。对于缺陷报告，请附上复现步骤、环境信息和日志截图。

2. **派生仓库并创建分支**：将主仓库 Fork 至您的个人账号，然后基于 `main` 分支创建新的功能分支，分支命名建议使用 `feature/简短描述` 或 `fix/问题编号` 格式，避免直接在 main 分支上修改。

3. **编写代码并添加测试**：遵循项目 ESLint 与 Prettier 配置编写代码，确保所有现有测试通过，并为新增代码添加对应的单元测试或集成测试。提交信息应使用约定式提交格式（如 `feat: 增加链接批量导入功能`）。

4. **签署开发者原产地证书**：所有贡献必须附带 `Signed-off-by` 行，以表明您有权利提交该代码并同意将其以 MIT 协议发布。可通过 `git commit -s` 自动添加。

5. **发起拉取请求**：将您的分支推送到派生仓库，然后向主仓库的 `main` 分支发起 Pull Request。请清晰描述改动内容、关联议题编号以及测试结果，等待维护者审核与合并。

## 常见问题

**Q1：QiuSphere 是否存储用户提交的链接内容或快照？**

A1：不会。项目仅存储链接的元数据（标题、描述、分类、URL 字符串），不抓取、不缓存、不代理目标站点的实际内容。所有跳转均由用户浏览器直接发起，项目本身不承担第三方内容的任何责任。

**Q2：如何将现有书签批量导入 QiuSphere？**

A2：管理员可在后台管理面板使用“导入”功能，支持 JSON 和 CSV 格式。JSON 格式需符合 `[{ "title": "...", "url": "...", "category": "..." }]` 结构；CSV 需包含 `title,url,category` 三列。导入前建议先导出当前数据作为备份。

**Q3：链接状态巡检显示“不可用”但实际可以访问，是什么原因？**

A3：巡检模块默认使用 HEAD 请求并设置 3 秒超时，某些站点可能屏蔽 HEAD 请求或响应较慢。您可以在配置文件中调整 `checkTimeout` 参数，或切换为 GET 请求模式。此外，部分站点需要特定的 User-Agent，也可在配置中自定义。

## 许可证

MIT License

Copyright (c) 2026 QiuSphere Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 8 | 生成时间: 2026-07-04 21:40:32

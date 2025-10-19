# Next.js App Router 课程 — 启动模板（中文介绍）

本仓库是 Next.js App Router 课程的起始模板。它包含一个示例的仪表盘（Dashboard）应用，用于学习 App Router、服务器组件、数据获取、表单与变更、样式与可访问性、身份认证以及与数据库交互等主题。

本项目已预置现代前端技术栈并遵循 Next.js 官方课程结构，适合作为学习与演示用的基础代码。

## 技术栈
- Next.js 15（App Router）
- React 19
- TypeScript 5
- Tailwind CSS 3（含 @tailwindcss/forms）
- Heroicons React 图标库
- NextAuth（v5 beta）用于身份认证
- @vercel/postgres 作为数据库访问客户端
- 其他工具：Zod、use-debounce 等

## 功能概览
- 营销着陆页与登录页
- 仪表盘框架与布局（持久侧边栏导航）
- Dashboard 概览卡片、收入图表、最新发票列表等模块
- 客户与发票数据表格（含搜索、筛选、操作按钮）
- 创建/编辑发票的表单与校验
- 骨架屏与加载状态展示
- API Route 示例（/app/seed 和 /app/query，代码默认注释，配合课程解锁）

提示：为了配合课程练习，仓库中部分查询与数据获取逻辑是注释状态，需按课程指引逐步取消注释、完善实现。

## 目录结构（节选）
- app/
  - page.tsx：首页（营销页）
  - layout.tsx：应用根布局
  - dashboard/：仪表盘模块（含 customers、invoices 子路由）
  - ui/：通用 UI 组件（如表单、表格、样式等）
  - lib/：工具与类型定义（definitions.ts、utils.ts、placeholder-data.ts 等）
  - seed/route.ts：种子数据 API（默认注释，用于演示）
  - query/route.ts：查询演示 API（默认注释，用于演示）
- public/：静态资源（示例图片等）
- tailwind.config.ts：Tailwind 配置
- next.config.ts：Next.js 配置

## 本地开发
1. 安装依赖
   - 推荐使用 pnpm
   - pnpm i
2. 启动开发服务器
   - pnpm dev（默认 http://localhost:3000）
3. 生产构建与启动
   - pnpm build
   - pnpm start

## 环境变量
复制 .env.example 为 .env 或 .env.local，并按需填写：
- 与 Vercel Postgres 相关的连接串与账号（POSTGRES_*）
- NextAuth 相关配置（AUTH_SECRET、AUTH_URL）

示例见根目录的 .env.example（课程中也会指导如何在 Vercel 控制台创建并复制环境变量）。

## 数据库与种子数据
- /app/seed/route.ts 与 /app/query/route.ts 中含有演示代码，默认被注释。
- 按课程指引取消注释后，可通过 API 路由执行示例的建表、写入与查询逻辑（@vercel/postgres）。
- 这些文件用于教学演示，生产项目中请使用更完善的迁移与数据管理流程。

## 学习建议
- 从 README 与课程大纲开始，先跑通本地环境与基础路由
- 按模块（数据获取、表单与变更、样式与可访问性、认证等）逐步解锁注释代码
- 观察 app/ui 与 app/lib 的组织方式，学习可复用 UI 与类型/工具的拆分

## 参考
- Next.js 官方课程（Learn）：https://nextjs.org/learn
- Next.js 文档：https://nextjs.org/docs
- Tailwind CSS：https://tailwindcss.com
- NextAuth.js：https://authjs.dev
- Vercel Postgres：https://vercel.com/docs/storage/vercel-postgres

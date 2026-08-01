# 项目档案（project-profile）模板

> 使用方式：新项目首次使用小队时，协调者派**架构师**基于本模板建立 `<项目仓库>/docs/squad/project-profile.md`。
> 此后所有角色的"现状调研" = 读档案 + 只补本次需求相关的 delta。**档案随项目演进保持更新**（发现过时就改，或在交付时由开发者顺手更新）。
> 删除本说明段落后使用。

# 项目档案：<项目名>

## 技术栈
- 前端：<React 版本、构建工具（Vite/Next.js…）、语言（TS?）>
- 后端：<Node 版本、框架（Express/Fastify/NestJS/Hono…）>
- 数据层：<ORM（Prisma/Drizzle…）、数据库、迁移工具>
- 测试：<单测（Vitest/Jest）、组件测试（Testing Library?）、E2E（Playwright?）>
- 包管理：<pnpm/npm/yarn，monorepo 结构（如有）>

## 目录约定
<一张简图：路由在哪、API 在哪、组件在哪、hooks 在哪、类型在哪>
```
src/
├── app/ 或 pages/        # 路由
├── components/           # 共享组件
├── hooks/                # 共享 hooks
├── lib/ 或 server/       # API / 业务逻辑
└── types/                # 共享类型（前后端契约类型放哪）
```

## 可复用资产清单
- 组件库：<UI 库（shadcn/MUI/antd…）+ 项目自有关键组件（表格、表单、空态、错误态…）>
- hooks：<数据获取、表单、权限等关键 hooks>
- API client：<fetch 封装 / TanStack Query 用法 / 错误处理约定>
- 工具：<格式化、校验（zod?）、日期等>

## API 约定
- 路由风格：<REST / RPC / tRPC>
- 响应格式：<成功/失败的统一结构>
- 错误码约定：
- 鉴权方式：<cookie session / JWT / middleware 位置>
- 分页/排序约定：

## 代码风格硬约定
<Lint/格式化工具、命名约定、禁止事项（如"禁止裸 fetch，必须走 apiClient"）>

## 常用命令
- 安装 / 启动 dev：<命令 + 端口 + dev server URL>
- 构建 / 类型检查：
- 测试：<单测、E2E 命令>
- 数据库迁移 / seed：

## 验收入口
- 本地 dev 地址：
- 测试账号 / 测试数据准备方式：
- 验收者注意事项：<如需先 seed 数据、feature flag 等>

## 已知坑
<项目特有的坑：奇怪的构建配置、必须重跑的命令、有副作用的全局状态…>

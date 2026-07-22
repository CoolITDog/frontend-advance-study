# Frontend Advance Study

前端进阶学习 Monorepo，围绕三个方向系统性提升工程能力。

## 学习方向

### React 深度研究 (`packages/react-deep-demo`)

夯实地基。深入 React 底层机制，不止于会用，更要理解为什么这样设计。

- Fiber 架构与调度机制
- Hooks 原理与自定义 Hook 设计模式
- 状态管理方案对比与实现（Redux / Zustand / Jotai）
- 并发模式（Concurrent Mode）与 Suspense
- 性能优化：渲染控制、memo 策略、虚拟列表
- React Server Components 原理

### 可视化大屏 (`packages/visual-screen`)

打造差异化特长。掌握数据可视化从底层渲染到上层编排的完整链路。

- Canvas / SVG / WebGL 渲染原理
- ECharts / D3.js 深度使用与二次封装
- 大屏自适应方案（rem / scale / vw）
- 实时数据流与 WebSocket 驱动
- 地图可视化（高德 / Mapbox）
- 动效与过渡设计

### Next.js 全栈 (`packages/next-admin-server`)

拓宽能力边界。用 Next.js 打通前后端，具备独立交付完整应用的能力。

- App Router 与文件系统路由
- Server Actions 与数据获取模式
- 中间件、鉴权（NextAuth）与权限控制
- Prisma ORM + 数据库设计
- API 设计与后端逻辑组织
- 部署与 CI/CD

## 技术栈

- 包管理：pnpm workspace
- 语言：TypeScript
- 构建：Vite / Next.js
- 代码规范：ESLint + Prettier

## 开始使用

```bash
# 安装依赖
pnpm install

# 启动子项目
pnpm --filter react-deep-demo dev
pnpm --filter visual-screen dev
pnpm --filter next-admin-server dev
```

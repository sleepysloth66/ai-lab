# 用户端 (Client)

用户端前端应用，基于 [Next.js](https://nextjs.org) 构建，为终端用户提供访问界面。

## 项目定位

本项目是 ai-lab 全栈项目的一部分：

- **backend/** - 后端 API 服务（FastAPI）
- **frontend/** - 管理端（React + Vite）
- **client/** - 用户端（Next.js）← 当前模块

## 技术栈

- ⚡ [Next.js](https://nextjs.org) 16 - React 全栈框架
- ⚛️ [React](https://react.dev) 19 - 用户界面库
- 🎨 [Tailwind CSS](https://tailwindcss.com) 4 - 原子化 CSS 框架
- 📝 [TypeScript](https://www.typescriptlang.org) - 类型安全

## 快速开始

### 安装依赖

```bash
pnpm install
```

### 启动开发服务器

```bash
pnpm dev
```

在浏览器中打开 [http://localhost:3000](http://localhost:3000) 查看结果。

### 构建生产版本

```bash
pnpm build
```

### 启动生产服务器

```bash
pnpm start
```

## 项目结构

```
client/
├── app/                # App Router 页面和布局
│   ├── layout.tsx      # 根布局
│   ├── page.tsx        # 首页
│   └── globals.css     # 全局样式
├── public/             # 静态资源
├── next.config.ts      # Next.js 配置
├── tailwind.config.ts  # Tailwind CSS 配置
└── tsconfig.json       # TypeScript 配置
```

## 开发指南

### 代码规范

```bash
pnpm lint
```

### 与后端 API 对接

配置环境变量连接后端 API：

```bash
# .env.local
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## 相关文档

- [项目主文档](../README.md)
- [后端文档](../backend/README.md)
- [管理端文档](../frontend/README.md)
- [部署文档](../deployment.md)
- [开发文档](../development.md)

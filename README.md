# 中国基金持仓股票网站

一个使用 Next.js 14 构建的展示中国基金收益排名前30的持仓股票网站。

## 功能特性

- 📊 展示收益排名前30的基金列表
- 📈 基金详情页面，包含持仓股票明细
- 📉 持仓股票按仓位从高到低排序
- 📊 可视化图表：仓位分布、行业分布
- 🔍 支持按仓位、市值、涨跌幅排序
- 📱 响应式设计，适配桌面和移动设备

## 技术栈

- **框架**: Next.js 14 (App Router)
- **语言**: TypeScript
- **样式**: Tailwind CSS
- **UI组件**: shadcn/ui
- **数据表格**: TanStack Table (React Table)
- **图表**: Recharts
- **HTTP客户端**: Axios
- **状态管理**: Zustand

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

打开 [http://localhost:3000](http://localhost:3000) 查看网站。

### 构建生产版本

```bash
npm run build
```

### 启动生产服务器

```bash
npm start
```

## 项目结构

```
fund-detail/
├── app/
│   ├── (dashboard)/          # 仪表板布局
│   │   ├── layout.tsx        # 仪表板布局
│   │   ├── page.tsx          # 基金排名首页
│   │   └── fund/[id]/        # 基金详情页
│   │       ├── page.tsx
│   │       └── loading.tsx
│   ├── api/                  # API路由
│   │   ├── funds/            # 基金数据API
│   │   │   ├── route.ts
│   │   │   └── [id]/route.ts
│   │   └── holdings/         # 持仓数据API
│   │       └── route.ts
│   ├── layout.tsx            # 根布局
│   └── globals.css           # 全局样式
├── components/
│   ├── ui/                   # shadcn/ui组件
│   ├── fund/                 # 基金相关组件
│   ├── holdings/             # 持仓相关组件
│   └── layout/               # 布局组件
├── lib/
│   ├── api/                  # API客户端
│   ├── data/                 # 数据相关
│   └── utils/                # 工具函数
└── public/                   # 静态资源
```

## 数据说明

当前版本使用模拟数据。在生产环境中，可以接入以下公开API：

- 东方财富网
- 天天基金网
- 新浪财经

## 功能说明

### 基金排名页面

- 显示收益排名前30的基金
- 每只基金卡片显示：基金名称、代码、收益率、基金类型、管理公司
- 点击卡片进入基金详情页

### 基金详情页面

- 基金基本信息展示
- 持仓股票表格（按仓位从高到低排序）
- 支持按仓位、市值、涨跌幅排序
- 图表展示：仓位分布、行业分布

## 开发计划

- [x] 项目初始化
- [x] 基础组件开发
- [x] 页面开发
- [x] API路由
- [x] 数据可视化
- [ ] 接入真实API
- [ ] 数据导出功能
- [ ] SEO优化

## License

MIT
# Jijin

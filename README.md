<!-- Git 仓库地址：git@github.com:rick-peng-li/train-booking-system-web.git -->

# 火车票预订系统

## 项目简介

这是一个前后端分离的火车票预订系统示例项目，覆盖用户注册登录、车次查询、余票查看、下单占座、支付确认、订单历史、取消订单等典型业务流程。项目同时提供前端页面、后端接口和配套设计文档，适合用于功能演示、课程练习以及全栈项目拆解学习。

## 项目特点

- 支持用户注册、登录与登录态校验
- 支持按出发地、目的地、日期查询车次
- 支持按席别发起占座与下单流程
- 支持订单支付确认、订单详情、历史记录与取消
- 使用 Redis 处理缓存与并发占座控制
- 使用 MongoDB 存储用户、车次、订单等持久化数据
- 提供 OpenAPI 文档和多份需求/架构说明文档

## 项目结构

```text
train-booking-system-web/
├─ frontend/   # React + TypeScript + Vite 前端应用
├─ backend/    # Node.js + Express + MongoDB + Redis 后端服务
├─ docs/       # 项目需求、执行计划、前后端说明文档
└─ README.md
```

## 架构与技术栈

### 前端

- React 19
- TypeScript
- Vite 8
- React Router 7
- Sass
- Context API

前端代码位于 `frontend/src`，主要按 `components`、`pages`、`context`、`services`、`types`、`utils` 进行组织。当前页面包含首页、登录、注册、搜索、车次详情、支付、确认页、历史订单、个人中心等。

### 后端

- Node.js
- Express 5
- Mongoose
- Redis
- JWT
- Joi
- Razorpay
- Swagger UI

后端代码位于 `backend/src`，采用模块化单体结构，按业务域拆分为 `user`、`train`、`booking` 等模块，并结合 `controller / service / repository` 分层组织。基础设施相关代码集中在 `infrastructure`，通用中间件、工具、错误处理位于 `shared`。

### 数据与并发控制

- MongoDB：保存用户、车次、订单等核心业务数据
- Redis：承担缓存、占座锁、限流等职责
- JWT：处理接口鉴权
- Razorpay：模拟/对接支付确认流程

## 目录说明

- `frontend/README.md`：前端子项目说明
- `backend/README.md`：后端子项目说明
- `docs/project-overview-and-execution-plan.md`：项目总览与执行计划
- `docs/frontend-requirements.md`：前端需求说明
- `docs/backend-requirements.md`：后端需求说明
- `backend/docs/openapi.yaml`：接口契约定义
- `backend/docs/service-architecture.md`：后端架构说明

## 快速开始

### 运行前准备

本项目需要分别启动前端和后端，建议本地准备以下环境：

- Node.js 18 及以上
- npm
- MongoDB
- Redis

### 1. 安装依赖

先安装后端依赖：

```bash
cd backend
npm install
```

再安装前端依赖：

```bash
cd ../frontend
npm install
```

### 2. 配置后端环境变量

在 `backend` 目录下新建 `.env` 文件，至少补充以下配置：

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/Train-Ticket-Booking-System
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_jwt_secret
RAZORPAY_API_KEY=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

说明：

- `PORT` 默认为 `5000`
- `MONGODB_URI`、`REDIS_URL` 为后端启动的必要配置
- `JWT_SECRET` 用于登录鉴权
- `RAZORPAY_API_KEY`、`RAZORPAY_KEY_SECRET` 用于支付流程演示

### 3. 启动后端

```bash
cd backend
npm start
```

开发模式可使用：

```bash
npm run dev
```

启动后可访问：

- 接口根路径：`http://localhost:5000/api/v1`
- 健康检查：`http://localhost:5000/health`
- Swagger 文档：`http://localhost:5000/api-docs`

### 4. 启动前端

```bash
cd frontend
npm run dev
```

Vite 默认访问地址一般为：

- `http://localhost:5173`

### 5. 初始化演示数据

如需写入后端演示数据，可在 `backend` 目录执行：

```bash
npm run seed
```

## 启动说明与注意事项

- 根目录当前没有统一的工作区启动脚本，需要分别启动 `backend` 和 `frontend`
- 前端当前在 `frontend/src/services/api.ts` 中将接口地址写死为 `http://localhost:3000/api/v1`
- 后端默认端口是 `5000`，本地联调时需要二选一：
  - 将后端 `PORT` 改为 `3000`
  - 或将前端接口基地址改为后端实际端口
- 若 MongoDB 或 Redis 未启动，后端服务无法正常完成完整业务流程

## 主要业务流程

1. 用户注册/登录
2. 按站点与日期搜索车次
3. 查看席别与余票
4. 发起占座与订单确认
5. 进入支付确认流程
6. 查看订单详情与历史订单
7. 发起取消订单

## 开发文档

建议按以下顺序阅读项目资料：

1. `docs/project-overview-and-execution-plan.md`
2. `docs/frontend-requirements.md`
3. `docs/backend-requirements.md`
4. `backend/docs/api-contracts.md`
5. `backend/docs/service-architecture.md`
6. `backend/docs/database-calls.md`
7. `backend/docs/cache-calls.md`
8. `backend/docs/state-machine.md`

## 适用场景

- 全栈项目练习
- 前后端协作流程演示
- 票务/库存并发控制场景学习
- React + Express + MongoDB + Redis 技术组合示例

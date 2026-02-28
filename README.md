# 📱 基于 SpringBoot 的手机购买商城系统

一个前后端分离结构的手机销售商城系统。  
后端基于 **SpringBoot** 构建，前端采用 **HTML + CSS + JavaScript** 实现页面展示与交互，完成手机商品的浏览、下单与后台管理等核心业务功能。

---

## 📌 项目简介

本项目是一个面向手机销售业务的 B/S 架构商城系统，主要实现：

- 手机商品展示
- 商品分类管理
- 购物车功能
- 订单管理
- 用户管理
- 后台商品管理

系统采用 SpringBoot 作为核心框架，结合 MyBatis/JPA 实现数据持久化，前端使用原生三件套完成页面设计与数据交互。

---

## 🏗 技术架构

### 后端技术栈

- SpringBoot
- Spring MVC
- MyBatis / JPA
- MySQL
- Maven
- RESTful API

### 前端技术栈

- HTML5
- CSS3
- JavaScript
- Ajax（前后端数据交互）

---

## 🚀 核心功能模块

### 🏠 1. 首页模块

- 热门手机展示
- 推荐机型展示
- 轮播图广告展示
- 商品快速跳转

---

### 📂 2. 商品模块

- 手机分类展示（如华为、苹果、小米等）
- 商品详情页
- 商品参数介绍
- 商品库存展示

---

### 🛒 3. 购物车模块

- 添加商品到购物车
- 修改商品数量
- 删除购物车商品
- 自动计算总金额
- 提交订单

---

### 📦 4. 订单模块

- 订单生成
- 订单状态管理（待支付 / 已支付 / 已发货 / 已完成）
- 历史订单查询

---

### 👤 5. 用户模块

- 用户注册
- 用户登录
- 修改个人信息
- 修改密码

---

### 🔐 6. 后台管理模块

- 商品信息管理（增删改查）
- 分类管理
- 用户管理
- 订单管理
- 数据统计

---

## 🗄 数据库设计（核心表）

### 1️⃣ 用户表（user）

- id
- username
- password
- phone
- address
- create_time

---

### 2️⃣ 商品表（product）

- id
- name
- brand
- price
- stock
- description
- image
- category_id

---

### 3️⃣ 分类表（category）

- id
- category_name

---

### 4️⃣ 购物车表（cart）

- id
- user_id
- product_id
- quantity

---

### 5️⃣ 订单表（orders）

- id
- user_id
- total_price
- status
- create_time

---

### 6️⃣ 订单详情表（order_item）

- id
- order_id
- product_id
- quantity
- price

---

## 🔄 系统业务流程

1️⃣ 用户注册/登录  
2️⃣ 浏览手机商品  
3️⃣ 查看商品详情  
4️⃣ 加入购物车  
5️⃣ 提交订单  
6️⃣ 后台管理员处理订单  

---

## 💡 项目亮点

- 使用 SpringBoot 构建标准三层架构
- 前后端通过 Ajax 实现异步交互
- RESTful 风格接口设计
- 模块划分清晰，结构规范
- 完整的电商业务流程实现
- 支持后台管理系统

---

## 🔮 后续优化方向

- 集成 Spring Security 实现权限管理
- 引入 Redis 优化缓存
- 增加支付模块
- 实现商品搜索功能
- 引入前端框架（Vue/React）进行前后端分离重构
- 部署至云服务器实现线上访问

---

## 📜 项目用途

- 软件工程课程设计
- SpringBoot 实战练习项目
- 电商系统开发基础案例
- 简历项目展示

---

## 📌 License

本项目仅用于学习与教学实践。

# ShaoShop 小程序

## 1. 项目简介

ShaoShop 是一个功能相对完善的微信电商小程序客户端。项目包含首页、商品分类、购物车、我的四大模块，以及商品搜索、商品详情、地址管理、下单结算、优惠券等完整的购物流程。

## 2. 功能特性

- **首页展示**：轮播图、商品推荐等。
- **商品模块**：商品分类浏览、商品搜索、商品详情展示。
- **购物流程**：支持将商品加入购物车、管理购物车商品、从购物车下单。
- **订单结算**：选择收货地址、优惠券、进行结算。
- **用户中心**：管理个人信息、收货地址、查看优惠券等。

## 3. 技术栈

- **前端框架**：原生微信小程序 (WXML, WXSS, JavaScript)
- **状态管理/扩展**：
  - `miniprogram-computed`: 为 Page 和 Component 提供类似 Vue 的 computed 计算属性。
  - `spa-custom-hooks`: 提供 Hooks 能力，用于逻辑复用。
- **UI**：
  - 部分使用 `Bootstrap-MiniProgram` 样式库。
  - 使用 `iconfont` 展示图标。
  - 自定义导航栏组件。
- **后端通信**：
  - 所有请求通过 `wx.request` API 发送。
  - 在 `api/http.js` 中对请求进行了统一封装，使用 Promise 进行异步处理。
  - 通过在请求头中携带 Token 进行用户认证。

## 4. 目录结构

```
ShaoShop/
├── api/                    # API 请求封装
│   └── http.js
├── app.js                  # 小程序入口文件
├── app.json                # 小程序全局配置
├── app.wxss                # 全局样式
├── components/             # 可复用组件
│   └── custom-navbar/      # 自定义导航栏
├── fonts/                  # 图标字体
├── image/                  # 项目图片资源
├── miniprogram_npm/        # npm 包
├── package.json            # 项目依赖
├── pages/                  # 主包页面
│   ├── index/              # 首页
│   ├── classification/     # 分类页
│   ├── cart/               # 购物车
│   ├── mine/               # 我的
│   ├── productDetail/      # 商品详情
│   ├── addressManagement/  # 地址管理
│   ├── newAddress/         # 新增地址
│   ├── searchInput/        # 搜索页
│   ├── settlement/         # 结算页
│   └── coupon/             # 优惠券
├── styles/                 # 全局样式库
│   └── Bootstrap-MiniProgram/
└── utils/                  # 工具函数
```

## 5. 如何运行

1.  **克隆项目**：

    ```bash
    git clone https://github.com/HuaHua-Technophile/ShaoShop-Admin.git
    ```

2.  **安装依赖**：

    - 打开微信开发者工具，点击 "工具" -> "构建 npm"。
    - 或者在项目根目录下执行 `npm install`。

3.  **配置后端服务**：

    - 本项目的前端代码需要配合后端服务才能正常运行。
    - 请根据你的后端服务地址，修改 `api/http.js` 文件中的 `https` 常量。

    ```javascript
    export const https = "http://your-backend-api-address";
    ```

4.  **运行小程序**：
    - 在微信开发者工具中，选择 "编译" 即可查看效果。

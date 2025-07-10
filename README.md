<p align="center">
  <a href="https://github.com/HuaHua-Technophile/ShaoShop">
    <img src="https://imglink.win/image/2025/07/11/GWAZu.png" width="200" alt="ShaoShop Logo">
  </a>
</p>

<h1 align="center">韶商汇 (ShaoShop)</h1>

<p align="center">
  <strong>一站式本地购物平台 | 韶汇苑, 更惠源, 为会员</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-微信小程序-green?style=flat" alt="Platform">
  <img src="https://img.shields.io/github/repo-size/HuaHua-Technophile/ShaoShop?style=flat" alt="Repo Size">
  <a href="https://github.com/HuaHua-Technophile/ShaoShop/stargazers">
    <img src="https://img.shields.io/github/stars/HuaHua-Technophile/ShaoShop?style=flat&logo=github" alt="Stars">
  </a>
  <a href="https://github.com/HuaHua-Technophile/ShaoShop/fork">
    <img src="https://img.shields.io/github/forks/HuaHua-Technophile/ShaoShop?style=flat&logo=github" alt="Forks">
  </a>
</p>

## ✨ 项目简介

韶商汇 (ShaoShop) 是一个功能完备、体验流畅的微信电商小程序客户端。我们致力于打造一个便捷的本地化购物平台——“韶汇苑”，为会员提供“更惠源”的优质商品与服务。项目实现了从商品浏览、搜索、购物车到下单、结算、用户管理等全套电商核心功能。

## 🚀 功能特性

- 🏠 **首页展示**：精美的轮播图、个性化的商品推荐，打造愉悦的购物起点。
- 🛍️ **商品模块**：清晰的商品分类浏览，强大的商品搜索功能，以及详尽的商品详情展示。
- 🛒 **购物流程**：支持将商品轻松加入购物车，方便地管理购物车商品，并能快捷地从购物车下单。
- 💳 **订单结算**：灵活选择收货地址、使用优惠券，完成最终的结算流程。
- 👤 **用户中心**：提供完善的用户功能，包括管理个人信息、维护收货地址、查看优惠券等。

## 🛠️ 技术栈

- **前端框架**：原生微信小程序 (WXML, WXSS, JavaScript)
- **增强能力**：
  - 🧩 `miniprogram-computed`: 为页面和组件引入响应式的计算属性，简化逻辑。
  - 🔗 `spa-custom-hooks`: 提供强大的 Hooks 能力，实现逻辑的高效复用。
- **UI & 视觉**：
  - 💅 `Bootstrap-MiniProgram`: 引入成熟的样式库，提升开发效率。
  - ✨ `iconfont`: 使用矢量图标字体，保证图标清晰美观。
  - 🎨 自定义导航栏组件，提供更统一、灵活的界面体验。
- **后端通信**：
  - 📡 所有 API 请求均通过 `wx.request` 发起。
  - 📦 在 `api/http.js` 中对请求进行统一封装，采用 Promise 进行优雅的异步处理。
  - 🔑 通过在请求头中携带 Token 实现安全可靠的用户认证。

## 📁 目录结构

```
ShaoShop/
├── api/                    # 📦 API 请求封装
│   └── http.js
├── app.js                  # 🚀 小程序入口文件
├── app.json                # ⚙️ 小程序全局配置
├── app.wxss                # 🎨 全局样式
├── components/             # 🧩 可复用组件
│   └── custom-navbar/      # 导航栏组件
├── fonts/                  # ✒️ 图标字体
├── image/                  # 🖼️ 项目图片资源
├── miniprogram_npm/        # 📦 npm 包
├── package.json            # 📄 项目依赖
├── pages/                  # 📄 主包页面
│   ├── index/              # 首页
│   ├── classification/     # 分类页
│   ├── cart/               # 购物车
│   ├── mine/               # 我的
│   ├── productDetail/      # 商品详情
│   ├── addressManagement/  # 地址管理
│   ├── newAddress/         # 新增/编辑地址
│   ├── searchInput/        # 搜索页
│   ├── settlement/         # 结算页
│   └── coupon/             # 优惠券
├── styles/                 # 💅 全局样式库
│   └── Bootstrap-MiniProgram/
└── utils/                  # 🛠️ 工具函数
```

## 🏃 如何运行

1.  **克隆项目** 克隆此仓库到您的本地计算机：

    ```bash
    git clone https://github.com/HuaHua-Technophile/ShaoShop.git
    ```

2.  **安装依赖** 🛠️

    - 打开微信开发者工具，导入项目，然后点击菜单栏中的 "工具" -> "构建 npm"。
    - 或者，在项目根目录下打开终端，执行 `npm install` 命令。

3.  **配置后端服务** ⚙️

    - 本项目的前端代码需要配合 [ShaoShop-Admin](https://github.com/HuaHua-Technophile/ShaoShop-Admin) 后端服务才能完整运行。
    - 请根据您的后端服务实际地址，修改 `api/http.js` 文件中的 `https` 常量。

    ```javascript
    // api/http.js
    export const https = "http://your-backend-api-address";
    ```

4.  **运行小程序** ✅
    - 在微信开发者工具中，点击 "编译" 按钮即可在模拟器中查看效果。

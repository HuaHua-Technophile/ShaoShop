<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ShaoShop@main/docs/showcase/shaoshop-banner.jpg" width="960" alt="韶商汇微信小程序源码封面，右侧是装着橘子和青菜的编织购物袋">
</p>

<h1 align="center"><a name="韶商汇--shaoshop"></a><a name="-韶商汇--shaoshop"></a><a name="-韶商汇"></a>🛒 韶商汇</h1>

<div align="center">
  <a href="#guide-4"><img alt="微信小程序" src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F-6252ac?style=flat-square"></a>
  <a href="#guide-3"><img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-087c90?style=flat-square"></a>
  <a href="#guide-2"><img alt="确认订单" src="https://img.shields.io/badge/%E7%A1%AE%E8%AE%A4%E8%AE%A2%E5%8D%95-7250bd?style=flat-square"></a>
</div>

<div align="center">

**一个可以从商品分类一路读到确认订单页的微信小程序前端。** 用 WXML、WXSS 和 JavaScript 编写。

</div>

<div align="center">

[🛒 选一袋橘子](#用一袋橘子走一遍) · [🧰 调试](#在本机调试)<br>[项目介绍](https://huahua-technophile.github.io/ShaoShop/) · [配套管理端](https://github.com/HuaHua-Technophile/ShaoShop-Admin)

</div>

<div align="center">

*项目封面使用生成插画。*

</div>

<a name="从哪里开始"></a>

## 🧭 从哪里开始

<div align="center">

[![韶商汇四步购物流程图：找商品、选规格、勾选购物车、到确认订单页](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ShaoShop@main/docs/showcase/checkout-flow.jpg)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ShaoShop@main/docs/showcase/checkout-flow.jpg)

</div>

<div align="center">

*上图按现有源码绘制，点开可看大图。阅读图片以外的实现细节，可从[源码地图](#源码地图)进入。*

</div>

> [!NOTE]
> 当前可核对至确认订单页，包含商品规格、价格和收货信息的展示。提交订单与支付尚未接完。

<a name="用一袋橘子走一遍"></a>

<a name="guide-2"></a>

## 🍊 用一袋橘子走一遍

> **测试起点** · 当季橘子 / 500 g 每袋 / 在购物车把 1 袋改成 2 袋

以下商品和规格是测试数据示例，可替换成自己的测试接口中的任一商品。

1. **在分类里找到商品。** 假设测试商品目录中有一条「当季橘子」，从分类页点进商品详情，记录当前商品名称和可选规格。[分类页源码](pages/classification/classification.js)
2. **选规格后再入车。** 在详情中选择「500 g / 袋」，数量设为 1，再点「加入购物车」。详情组件将规格选择、数量变化和加入购物车分别放在 `selectThisNorm`、`changeQuantity` 和 `addCart`。[商品详情源码](pages/productDetail/productDetail.js)
3. **在购物车确认这次选什么。** 找到刚才的商品，把数量从 1 改为 2，勾选这一项。项目将勾选、数量更新、删除和结算入口放在购物车页面，适合对照界面查看每个动作会走到哪段代码。[购物车源码](pages/cart/cart.js)
4. **打开确认订单页。** 从购物车点结算，检查确认页的商品和收货信息区域。现有结算模板有按钮绑定，配套脚本还没有完成订单提交和支付处理。本仓库可核对的流程到确认页为止。[确认页模板](pages/settlement/settlement.wxml) · [确认页脚本](pages/settlement/settlement.js)

<a name="源码地图"></a>

<a name="guide-3"></a>

## 🗂️ 源码地图

| 层级 | 入口 | 看点 |
| --- | --- | --- |
| 页面与导航 | [`app.json`](app.json) | 注册小程序页面，配置首页、分类、购物车和我的四个底部入口。 |
| 启动阶段 | [`app.js`](app.js) | 处理小程序启动、字体加载和微信登录。复查启动请求时从这里进入。 |
| 请求层 | [`api/http.js`](api/http.js) | 将业务请求集中交给 `wx.request`，通过 `https` 变量配置 API 基础地址。 |
| 商品与购物车 | [详情页](pages/productDetail/) · [购物车](pages/cart/) | 规格选择、数量调整、加入购物车、勾选与确认页导航。 |
| 结算与地址 | [结算页](pages/settlement/) · [地址管理](pages/addressManagement/) · [地址表单](pages/newAddress/) | 结算布局、地址列表及表单。 |
| 复用界面 | [`components/`](components/) · [`styles/`](styles/) | 共用组件和样式。 |

项目保留了[搜索页](pages/searchInput/)和[优惠券页](pages/coupon/)的界面入口。这两个页面的脚本以生命周期方法为主，关键词检索与优惠券使用的完整流程仍需接入。

<a name="在本机调试"></a>

<a name="guide-4"></a>

## 🧰 在本机调试

准备 Git、[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)、有权限的测试小程序和兼容的 HTTPS 业务测试 API。只有源码时，可以先看页面模板和请求封装，登录及业务数据联调依赖测试服务。

```sh
git clone https://github.com/HuaHua-Technophile/ShaoShop.git
cd ShaoShop
```

1. **导入前先换好 API。** 在本地代码副本里，把 [`api/http.js`](api/http.js) 的 `https` 基础地址换成授权的 HTTPS 测试 API。小程序启动时会请求字体并发起登录，先修改地址再导入或编译，避免请求原有环境。
2. **导入根目录。** 在微信开发者工具中选择含 `app.json` 的目录，用获准使用的测试小程序配置导入。按[微信网络请求文档](https://developers.weixin.qq.com/miniprogram/dev/framework/ability/network.html)设置对应的请求合法域名。
3. **按需重建 npm。** 仓库已包含 `miniprogram_npm`。如果需要重建，准备 Node.js 和 npm，先在根目录运行 `npm ci`，再在微信开发者工具中选择「工具 → 构建 npm」。依赖与版本见 [`package.json`](package.json) 和 [`package-lock.json`](package-lock.json)。
4. **沿一条短路径检查。** 启动并打开首页，在调试器确认登录和商品请求使用刚配置的测试域名。用测试商品走一遍「详情 → 购物车 → 确认订单」，先检查导航，再核对接口返回。

| 遇到的现象 | 优先检查 |
| --- | --- |
| 导入后提示找不到 npm 模块 | 确认导入路径是仓库根目录，再按上面的步骤重建 npm。 |
| 页面能打开，但登录或商品请求失败 | 查看开发者工具的网络面板，核对 HTTPS 地址、合法域名、测试 AppID 与服务配置。 |
| 修改数量后数据没有回显 | 从 [`changeGoodsNum`](pages/cart/cart.js#L133) 对照请求结果，再检查购物车刷新后的数据。 |
| 确认页能打开，但点击按钮未提交 | 核对[确认页模板](pages/settlement/settlement.wxml)的事件绑定和[页面脚本](pages/settlement/settlement.js)，当前代码尚缺对应提交处理。 |

<a name="配套项目与接口"></a>

## 🔗 配套项目与接口

[**ShaoShop-Admin**](https://github.com/HuaHua-Technophile/ShaoShop-Admin) 是配套的 Vue 3 商城管理后台前端。小程序面向购物端，后台面向管理端。两者分别向业务 API 发请求，搭建测试环境时需要另行准备兼容的服务。

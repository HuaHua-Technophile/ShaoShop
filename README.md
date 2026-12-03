# 韶商汇 · ShaoShop

<p>
  <img src="docs/showcase/shaoshop-banner.jpg" alt="韶商汇微信小程序源码封面，右侧是装着柑橘和青菜的编织购物袋" width="960">
</p>

韶商汇是一个面向本地购物的微信小程序客户端。首页和分类页负责找商品。进入详情后可以选规格、改数量，再把商品放进购物车。这份源码也保留了从购物车到确认订单页的界面。

[看项目介绍](https://huahua-technophile.github.io/ShaoShop/) · [查看管理后台源码](https://github.com/HuaHua-Technophile/ShaoShop-Admin)

## 从找商品到确认订单

| 在小程序里 | 对应源码 |
| --- | --- |
| 从首页或分类进入商品详情 | [首页](pages/index/)、[分类页](pages/classification/) |
| 选择规格和数量、加入购物车 | [商品详情页](pages/productDetail/) |
| 勾选商品、调整数量、进入确认订单 | [购物车](pages/cart/)、[确认订单页](pages/settlement/) |
| 收货地址与优惠券页面 | [地址管理](pages/addressManagement/)、[优惠券页](pages/coupon/) |

项目用原生微信小程序的 WXML、WXSS 和 JavaScript 编写。四个底部入口在 [`app.json`](app.json) 中配置，页面通过 [`api/http.js`](api/http.js) 封装的 `wx.request` 访问业务接口。

## 在本机调试

1. 克隆仓库，用[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)导入包含 `app.json` 的仓库根目录，使用自己有权限的测试小程序配置。
2. 仓库已包含 `miniprogram_npm`。如果要重建依赖，在根目录运行 `npm ci`，然后在开发者工具中选择「工具 → 构建 npm」。
3. 将 [`api/http.js`](api/http.js) 中的 `https` 基础地址换成自己的业务测试 API，按[微信网络请求文档](https://developers.weixin.qq.com/miniprogram/dev/framework/ability/network.html)配置对应的请求合法域名，再点「编译」。

登录、商品和购物车数据取决于实际接入的测试服务。GitHub Pages 用来读项目介绍。当前可从源码核实的结算流程到确认订单页为止。

## 管理后台

[ShaoShop-Admin](https://github.com/HuaHua-Technophile/ShaoShop-Admin) 是同一项目的 Vue 3 管理后台前端。小程序和后台各自通过接口与业务服务通信。搭建调试环境时，还需要准备兼容的业务 API。

封面为生成插图。

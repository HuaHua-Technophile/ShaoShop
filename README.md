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

购物车把本次选中的规格传给确认订单页。确认页会向测试服务读取选中商品的结算信息和默认收货地址，再显示在页面上。「确认订单」按钮保留在界面中，当前没有接上提交订单的处理逻辑。可以对照[结算界面](pages/settlement/settlement.wxml)和[结算脚本](pages/settlement/settlement.js)查看这一段。

## 在本机调试

~~~bash
git clone https://github.com/HuaHua-Technophile/ShaoShop.git
cd ShaoShop
~~~

1. 导入前，把本地副本的 [`api/http.js`](api/http.js) 中 `https` 的值换成获准使用的业务测试接口。程序一启动就会请求网络字体和登录接口。
2. 用[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)导入包含 `app.json` 的仓库根目录，选择自己有权使用的测试 AppID。按[微信网络请求文档](https://developers.weixin.qq.com/miniprogram/dev/framework/ability/network.html)设置测试域名。
3. 仓库已有 `miniprogram_npm`。如需重建，在根目录运行 `npm ci`，再在开发者工具里选择「工具 → 构建 npm」。依赖就绪后编译。

### 如果首页没有商品

先在开发者工具的「网络」中确认请求发到了测试域名，以及 [`app.js`](app.js) 发出的登录请求是否成功。若登录已通过，再检查测试服务是否提供分类、商品和规格数据。商品详情和购物车里的数据也来自接口。调试时使用测试账号，分享排查记录前去除登录响应与地址数据。

## 管理后台

[ShaoShop-Admin](https://github.com/HuaHua-Technophile/ShaoShop-Admin) 是同一项目的 Vue 3 管理后台前端。小程序和后台各自通过接口与业务服务通信。搭建调试环境时，还需要准备兼容的业务 API。

封面为生成插图。

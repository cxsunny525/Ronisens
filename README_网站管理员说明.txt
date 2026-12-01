Ronisens 网站新版文件包 —— 给网站管理员的说明
==============================================

一、这是什么
新版 Ronisens 首页沿用了现有 ronisens.com 的风格：白色顶栏、左图右黑底的首屏、居中的大标题、
产品照片网格、黑色区块、黑色页脚、方角大写按钮，字体同样是 Roboto / Source Sans。
纯 HTML + CSS，没有 JavaScript。直接双击 index.html 就能在电脑上预览。

  index.html             新版首页（所有内容都在这一页，顶部菜单跳到各个区块）
  assets/css/style.css   样式
  assets/img/            Logo、产品照片、合作伙伴 Logo、行业插图和首屏插图

页面从上到下依次是：
  首屏 → 关键数字 → Product Highlights（9 款产品）→ Solutions by Application（6 类应用）
  → Industry Solutions（6 个行业）→ One Partner, Many Technologies（自有技术 / 合作品牌 / 行业合作 / 工业品寻源）
  → What makes us special → Book a meeting → About Us + Partners → Contact → 页脚

二、图片说明（重要）
  - 9 张产品照片和 3 个合作伙伴 Logo（WeSpectra、TMS-Lite、Vico Imaging）取自现网站上我们自己上传的图片。
  - 现网站上的机械臂、拼图、乐高等背景大图是 GoDaddy 建站编辑器自带的 Getty 图库照片，
    授权通常只限在 GoDaddy 建站编辑器的网站里使用，所以新版没有用，改成了原创插图和色块。
    搬到别的主机后请不要再把那些照片复制过来。

三、上线方式
现在的网站是用 GoDaddy Website Builder（建站编辑器）做的，不能直接上传 HTML 文件。两种做法：

  方案 A：换成能放静态文件的主机
    - 可以用 GoDaddy Web Hosting（cPanel），或 Cloudflare Pages、Netlify 等静态网站托管；
    - 把本文件夹里的全部内容（保持目录结构）上传到网站根目录；
    - 再把 ronisens.com 的 A / CNAME 记录指向新主机。
    - 注意：只改网站相关的 A / CNAME 记录，不要动 MX 记录，否则 info@ronisens.com 收不到信。
    - 现网站上的产品子页面（Barcode Reader、Machine Vision 等）和 Knowledge Base 不在这个文件包里，
      搬家前请另外导出或重做。

  方案 B：继续用 GoDaddy Website Builder
    - 按本页的区块顺序和文字，在编辑器里调整现有首页；
    - assets/img 里的产品图、行业插图可以直接上传（SVG 若编辑器不支持，可先转成 PNG）。

四、表单与预约
  - "Book a meeting" 两个按钮和联系表单都会打开访客的邮件程序，发信到 info@ronisens.com。
  - 如果继续用 GoDaddy，可以保留 GoDaddy 自带的预约（Bookings）和表单功能，替换这几个按钮。

五、上线前请核对
  1. 产品卖点文字来自现网站和公司技术介绍，如有变化请更新。
  2. 地址、邮箱沿用现网站。

Ronisens 网站新版文件包 —— 给网站管理员的说明
==============================================

一、整体思路
新版保留现有 ronisens.com 的风格和多层结构，主要改的是业务内容：
从光源和视觉质检，扩展到测量传感、视觉部件和工业品供应寻源；
视觉质检部分按应用领域重新整理并补充了内容。

二、页面清单（11 页，纯 HTML + CSS，不用 JavaScript，双击 index.html 即可预览）
  index.html               首页（沿用原首页各区块，新增"What We Do"四条业务线、"Solutions by Application"、"One Partner, Many Technologies"）
  code-reader.html         产品 > Code Reader（原 Barcoder Reader 页：CX-500/1000/2000、Advanced Imaging Tools、Applications、Data Sheets、Subscribe）
  machine-vision.html      产品 > Machine Vision（原页内容，修正错别字）
  vision-components.html   产品 > Vision Components（原页标题误写为 "Innovative Robotics Solutions"，已改正，并为每个部件补了简介）
  measurement.html         产品 > Measurement（原页的介绍文字是建站模板的 RPA/机器人占位文字，已全部换成真实产品介绍）
  color-spectrum.html      产品 > Color Spectrum（同上，占位文字已替换）
  industrial-supply.html   产品 > Industrial Supply（新增：自动化部件、MRO 耗材、备件计划和寻源流程）
  solutions.html           Solutions（新增：六大应用领域、产品×应用对照表、行业）
  partners.html            Partners（新增：自有技术 / 代理品牌 / 行业合作，以及面向厂家的合作入口）
  knowledge-base.html      Knowledge Base（资料类别说明 + 申请访问；原站的会员登录区如保留 GoDaddy 可继续使用）
  contact.html             Contact（地址、地图、留言、预约）

三、修正的问题
  - 联系区的 Google 地图原来显示"出了点问题"，已改为免密钥的 Google 地图嵌入。
  - 首页产品区原来有重复的 "In-line Color Measurement"、缺图的 "Area and Linescan Camera"，已修正。
  - 错别字：Barcoder → Code Reader，Photometic → Photometric，angels → angles，recognization → recognition，virtural → virtual。

四、图片
  - 产品照片、应用案例图、数据表图片和合作伙伴 Logo，均取自现网站上我们自己上传的图片。
  - 原站的机械臂、拼图、乐高、行业背景大图是 GoDaddy 建站编辑器自带的 Getty 图库照片，授权一般只限在
    GoDaddy 建站编辑器的网站里使用，所以这一版改用了原创插图和色块。继续用 GoDaddy 的话，这些位置也可以换回编辑器里的照片。

五、上线方式
  方案 A：换成能放静态文件的主机（GoDaddy Web Hosting、Cloudflare Pages、Netlify 等），上传本文件夹全部内容，
          再把 ronisens.com 的 A / CNAME 记录指过去。只改网站记录，不要动 MX 记录，否则 info@ronisens.com 会收不到信。
  方案 B：继续用 GoDaddy Website Builder，按这一版的页面、区块和文字在编辑器里逐页更新。

六、表单与预约
  按钮和表单会打开访客的邮件程序发到 info@ronisens.com。继续用 GoDaddy 的话，可保留它自带的表单和 Bookings 预约功能。

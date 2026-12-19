# idealclover Blogroll

> 🍭 翠翠和他的朋友们的博客更新

[预览链接 blogroll.icl.moe](https://blogroll.icl.moe/)

![](https://s2.loli.net/2022/05/04/KTSp2DoxMEtCZWu.png)

> 仅收录友链博客文章，不代表翠翠本人观点

## 这是什么

因为自己在经营着 [个人网站](https://idealclover.top) ~~别骂了别骂了 会更新的~~ 所以也认识了一些有自己独立博客的校友朋友以及网络小伙伴们。

最初的时候还会时不时去友链中逛逛，但随着这个列表越来越长，自己也就没有时间精力一个个点进去了。往往点进去发现有新的更新，但我却一直没看到。

痛定思痛，想着用 RSS 的方式订阅自己友链们的博客更新，这样可以时常去拜访拜访。

说来也巧，自己的一个学弟 [orangex4](https://blog.orangex4.workers.dev/) 搞了个项目，聚合了我南的一些独立博客。想着就可以魔改一下，用到自己的友链们上。因此趁着五一假期搞了搞。

看了下，原项目的原理是通过 GitHub Actions 每天两次对列表进行爬取，生成出对应的静态网站并更新到 cloudflare workers 上，也是很巧妙了。

代码很强，傻翠就是狗尾续貂改了个小样式就拿来用了~ [预览链接 blogroll.icl.moe](https://blogroll.icl.moe/)

## 如何使用

如果你也想整一个的话，其实也不难，相对还是比较好办的

### Fork 项目

这个就不用我教了吧，看见右上角那个 fork 按钮了不，点就完事了！

生成一个自己的仓库之后好方便做更新和修改。

### 配置 CloudFlare

最重要的是先配置 CloudFlare，让整个链路先跑起来，之后的具体代码再怎么改都来得及。

CloudFlare 的网站在 [这里](https://cloudflare.com/)，注册账号之后先在左侧选中 `workers`， 注册一个 workers

然后在 [这里](https://dash.cloudflare.com/profile/api-tokens) 注册一个 api 密钥，并且在你 fork 的 GitHub 仓库中 `Settings` 的 `Secrets` 里添加一个叫 `CF_WORKERS_TOKEN` 的密钥，把刚刚申请的 api 密钥添加进去

最后进入到 [wrangler.toml](wrangler.toml) 中，修改这个文件里面的 `account_id` 和 `zone_id`，其中 `account_id` 可以在 `workers` 中获取到，而对于 `zone_id`，如果你没有自定义域名的诉求，可以在最前面加井号注释掉

修改完成并同步到 main 分支之后，GitHub Actions 应该会自动启动，观察执行情况就可以了。正常来讲应该会执行成功的。

### 本地部署与修改

既然基础已经跑起来了，接下来需要把它变成自己的，需要修改的有几处，当然，具体修改哪些看你需求：

更便捷的配置化功能什么的，接下来交给学弟实现吧。

- 修改获取的链接：直接修改这个 README.md 中下方的表格就可以了
- 修改 logo 等其他前端展现（已标记 TODO）
  - ./web/public/favicon.ico -- 网站 icon
  - ./src/assets/logo.png -- 页内显示 logo
  - ./src/index.html -- 页面 title
  - ./src/APP.vue -- 页内标题及 banner 文案
- 修改自动生成的 RSS 信息（已标记 TODO）：index.js

在本地想部署起来的话，直接 clone 你自己 fork 出的仓库到本地，然后作为标准 npm 项目去部署

```
# 安装依赖
npm install

# 开发
npm run dev

# 测试 RSS 获取

npm run gen

# 构建
npm run build
```

## 想加翠翠友链？

和 [关于](https://idealclover.top/about.html) 页面中的要求一样，可以在关于页面中进行申请，也可以直接在这个项目中提 [issue](https://github.com/idealclover/blogroll/issues) 或者直接提 [pull request](https://github.com/idealclover/blogroll/pulls)

但不保证照单全收哦！

## LICENSE

项目基于 [NJU-LUG/Blogroll](https://github.com/nju-lug/blogroll)，采用 [MIT Licence](./LICENSE)

## 傻翠的朋友 list

| 名称               | 网站                           | 描述（选填）                                                     | 头像（默认为/favicon.ico）                                                                             | RSS（默认为/feed）                       | 分类        |
| ------------------ | ------------------------------ | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------- | ----------- |
| idealclover        | https://idealclover.top        | 是翠翠的个人网站！                                               | https://idealclover.top/favicons/favicon-32x32.png?v=clover                                            | https://idealclover.top/feed             | friend      |
| NJU-LUG            | https://blogroll.njulug.org    |                                                                  | https://blogroll.njulug.org/favicon.ico                                                                | https://blogroll.njulug.org/rss.xml      | friend      |
| gq's blog          | https://zgq.me                 | 记录 Web 全栈工程、个人数字基建与日常思考。                                         | https://zgq.me/favicon.png                                                                             | https://zgq.me/feed.xml                  | friend      |
| bus1996            | https://bus1996.me             |                                                                  |                                                                                                        |                                          | friend      |
| HiKi               | https://www.aneureka.cn        |                                                                  |                                                                                                        |                                          | friend      |
| Zhihao Li          | https://lizhihao6.github.io    | 李志豪的个人主页                                                         | https://lizhihao6.github.io/images/favicon/favicon.ico                                                 |                                          | friend      |
| Jennifer's Blog    | https://jyzhangchn.github.io   |                                                                  | https://jyzhangchn.github.io/images/gavin.JPG                                                          |                                          | friend      |
| DIYgod             | https://diygod.cc              | 写代码是热爱，写到世界充满爱！                                   | https://diygod.cc/favicon.ico                                                                          | https://diygod.cc/feed                   | net         |
| 咸鱼不咸           | https://lcblog.cn              |                                                                  |                                                                                                        |                                          | net         |
| XZYMOE'S BLOG      | https://www.xzymoe.com         |                                                                  |                                                                                                        |                                          | net         |
| 张天昀的个人博客           | https://www.doowzs.com         | 张天昀的个人博客                                                         |                                                                                                        |                                          | friend      |
| 鹏鹏               | https://blog.chper.cn          |                                                                  |                                                                                                        |                                          | friend      |
| 毛若昕丨静水流深        | https://maorx.cn               | 这里是毛若昕的个人网站。                                          | https://assets.maorx.cn/icon-new.png                                                                   |                                          | friend      |
| Ice-Hazymoon 的博客 | https://imiku.me               | 向着现充的生活拼命咸鱼中                                      | https://imiku.me/icon.png                                                                              | https://imiku.me/index.xml               | net         |
| Zero の 日常          | https://mikuac.com             | 凉风乍起，一叶知秋。                                             | https://mikuac.com/img/avatar.jpg                                                                      | https://mikuac.com/atom.xml              | net         |
| ddadaal.me         | https://ddadaal.me             | ddadaal 的个人网站                                                    | https://ddadaal.me/favicon.ico                                                                         | https://ddadaal.me/rss.xml               | friend      |
| 杨尚臻           | https://www.yangshangzhen.com  | 这里是杨尚臻的个人网站。                                                     | https://www.yangshangzhen.com/images/avatar.png                                                        |                                          | friend      |
| 热铁盒软件           | https://www.retiehe.com        | 制作青柠起始页、AirPortal 空投快传等实用软件。                                     | https://assets.retiehe.com/rth-favicon-256.png                                                         |                                          | friend      |
| iznauy             | https://iznauy.github.io       |                                                                  | https://avatars0.githubusercontent.com/u/22297856?s=400&u=9ac5d0437ef685b62e402ed130d67d589d234f0b&v=4 |                                          | friend      |
| Literature         | https://www.literature.hk      |                                                                  |                                                                                                        |                                          | net         |
| JBESU              | https://jbesu.com              |                                                                  |                                                                                                        |                                          | friend      |
| 青空之蓝           | https://blog.ixk.me            | 站在时光一端，回忆过往记忆。                                     | https://blog.ixk.me/image/config/author/avatar.400x400.png                                             | https://blog.ixk.me/rss.xml              | net         |
| 樱花庄的白猫       | https://2heng.xin              |                                                                  | https://2heng.xin/wp-content/static/favicon-96x96.png                                                  | https://2heng.xin/feed/                  | net         |
| Eiinu           | https://www.eiinu.me           | 未来属于一心实现自己预言的人。                                                  | https://www.eiinu.me/favicon.png                                                                       | https://www.eiinu.me/rss.xml             | friend      |
| 辣椒の酱           | https://removeif.github.io     | 后端开发，技术分享                                               | https://removeif.github.io/images/avatar.jpg                                                           | https://removeif.github.io/atom.xml      | net         |
| BOHC!              | https://blog.hewanyue.com      | blog of hechao!                                                  | https://blog.hewanyue.com/images/touxiang.gif                                                          | https://blog.hewanyue.com/atom.xml       | friend      |
| Dennis             | https://www.domon.cn           | 专注个人成长                                                           | https://www.domon.cn/favicon.ico                                                                       | https://www.domon.cn/rss/                | net         |
| SangSir            | https://sangsir.com            | 艺术界的一朵奇葩                                                         | https://sangsir.com/favicon.ico                                                                        | https://sangsir.com/feed/                | net         |
| 恶魔菌の记事簿     | https://meow3.family.blog      | 半文艺、半动漫的二次元美少女的涂鸦簿！                                              | https://meow3.family.blog/wp-content/uploads/2019/03/cropped-f39fd-e79fade58f91e7b4abe889b2e7b3bbe5a4b4e5838f.jpeg?w=192 | https://meow3.family.blog/feed/          | net         |
| 蓝小柠的博客       | https://bleshi.com             | 是可爱的蓝孩子呀—                                                |                                                                                                        |                                          | net         |
| Aki's Blog | https://blog.aki.lv            | 迷い星のうた...                                                        | https://blog.aki.lv/favicon.png                                                                        | https://blog.aki.lv/rss.xml              | net         |
| Souta's Space | https://souta.cc               | 这可能是一个笨蛋的个人空间                                                    | https://souta.cc/favicon.ico                                                                           |                                          | net         |
| 无数                 | https://www.nonedata.com       | 脑洞和语言创造世界                                                        | https://gravatar.loli.net/avatar/8195a7772cd06cfc4fa303770d577c97                                      | https://www.nonedata.com/atom.xml        | net         |
| dna049             | https://dna049.com             |                                                                  |                                                                                                        |                                          | net         |
| Mengzelev's Blog   | https://mengzelev.github.io    |                                                                  |                                                                                                        |                                          | friend      |
| beyondstars        | https://exploro.one            |                                                                  |                                                                                                        |                                          | supporter   |
| Sukka              | https://blog.skk.moe           |                                                                  | https://cdn.skk.moe/favicon/favicon.ico?host=blog.skk.moe                                              | https://blog.skk.moe/atom.xml            | net         |
| fengkx's Blog      | https://www.fengkx.top         | fengkx 的博客，写我所想                                                  | https://www.fengkx.top/images/icons/icon-128x128.png                                                   | https://www.fengkx.top/atom.xml          | friend      |
| JosePhilo          | https://josephilo.com          |                                                                  |                                                                                                        |                                          | net         |
| 蝉时雨             | https://shiyu.me               |                                                                  | https://shiyu.me/icon.svg                                                                              | https://shiyu.me/feed                    | net         |
| ChrAlpha's Blog | https://blog.ichr.me           | 记录技术折腾、笔记、随笔和见闻。                                                 | https://blog.ichr.me/favicon.ico?favicon.0tweyr7yj90x5.ico                                             | https://blog.ichr.me/atom.xml            | net         |
| Spencer Woo        | https://spencerwoo.com         | Spencer 的个人网站和博客                                                 | https://spencerwoo.com/assets/logo.png                                                                 | https://spencerwoo.com/feed.xml          | supporter   |
| LadderOperator     | https://ladderoperator.top     |                                                                  | https://ladderoperator.top/img/favicon.jpg                                                             | https://ladderoperator.top/index.xml     | friend      |
| Reimu's blog  | https://blog.k8s.li            | 垃圾佬、搬砖社畜、运维工程师                                     | https://blog.k8s.li/images/favicon-32x32.png                                                           | https://blog.k8s.li/atom.xml             | net         |
| c0sMx              | https://www.c0smx.com          |                                                                  | https://c0smx.lajiya.cn/favicon.ico                                                                    |                                          | net         |
| 云游君的小站       | https://www.yunyoujun.cn       | 希望能成为一个有趣的人。                                         | https://www.yunyoujun.cn/favicon.svg                                                                   | https://www.yunyoujun.cn/atom.xml        | net         |
| 貓魚 – 2Cat.Net | https://2cat.net               | 記錄貓魚日常嘅生活感受同好玩趣事。                               | https://2cat.net/wp-content/uploads/2026/10/cropped-IMG_20261030_161633-192x192.png                    | https://2cat.net/feed/                   | net         |
| MiaoTony's小窝     | https://miaotony.xyz           | 仰望星空，脚踏实地，未来可期                                     | https://miaotony.xyz/favicon.ico                                                                       | https://miaotony.xyz/atom.xml            | net         |
| Timegg             | https://timegg.top             |                                                                  |                                                                                                        |                                          | lost-net    |
| Aengus 的技术小筑       | https://www.aengus.top         | Stay Hungry, Stay Foolish.                                       | https://www.aengus.top/upload/favicon.ico                                                              | https://www.aengus.top/rss.xml           | net         |
| ALID Blog          | https://calmtime.github.io     | A light in the dark                                              | https://calmtime.github.io/img/avatar-my.jpg                                                           | https://calmtime.github.io/feed.xml      | friend      |
| klaus & laura      | https://klauslaura.cn          |                                                                  |                                                                                                        |                                          | lost-net    |
| Kant               | https://deathfugue.com/        |                                                                  |                                                                                                        | https://deathfugue.com/index.php/feed/   | net         |
| OrangeX4's Blog    | https://blog.orangex4.workers.dev |                                                                  | https://blog.orangex4.workers.dev/images/icons/profile.jpg                                             |                                          | friend      |
| 划水小能手              | https://gerongcun.github.io    |                                                                  | https://gerongcun.github.io/images/favicon-32x32-next.png                                              |                                          | friend      |
| 王荣胜             | https://wangrongsheng.github.io | 王荣胜的学术主页                                                         | https://wangrongsheng.github.io/assets/images/etc/bitbug_favicon.ico                                   |                                          | net         |
| The Aspires   | https://www.aspires.cc         |                                                                  | https://www.aspires.cc/content/images/size/w256h256/2024/06/aspire-mono-margin.png                     | https://www.aspires.cc/rss/              | net         |
| Shimoko            | https://www.shimoko.com        |                                                                  | https://www.shimoko.com/img/shimocat_hu_9f98df2207bb9d49.jpg                                           | https://www.shimoko.com/index.xml        | net         |
| Oasis's Blog       | https://blog.imoasis.cn        |                                                                  |                                                                                                        |                                          | net         |
| Ryushane Blog | https://ryushane.github.io     |                                                                  | https://ryushane.github.io/img/favicon.ico                                                             | https://ryushane.github.io/feed.xml      | friend      |
| 吴志成的博客       | https://hitigerzzz.github.io   |                                                                  |                                                                                                        |                                          | friend      |
| 南雍随笔           | https://ydjsir.com.cn          |                                                                  | https://ydjsir.com.cn/img/favicon.png                                                                  | https://ydjsir.com.cn/atom.xml           | friend      |
| Fleur              | https://cyris.moe              | Cyris 的个人网站                                                      | https://cyris.moe/favicon.ico                                                                          | https://sound.cyris.moe/atom.xml         | net         |
| Dejavu's Blog      | https://blog.dejavu.moe        | Not for success, just for growing.                               | https://blog.dejavu.moe/avatar.webp                                                                    | https://blog.dejavu.moe/index.xml        | net         |
| remiliacn          | https://www.remiliacn.com      | 东拼西凑的个人小站                                               | https://avatars.githubusercontent.com/remiliacn                                                        |                                          | net         |
| 庆宇笔记           | https://qingyu.me              | A Rose by Any Other Name.                                        | https://qingyu.me/favicon.ico                                                                          | https://qingyu.me/feed/                  | friend      |
| 太隐               | https://wangyurui.com          | 一个人的思想发育史就是他的阅读史                                 | https://i.typlog.com/wangyr45/8354037003_3266735.png?x-oss-process=style/ss                            | https://wangyurui.com/feed.xml           | net         |
| 送报少年           | https://blog.okarin.cn         |                                                                  | https://blog.okarin.cn/favicon.ico                                                                     |                                          | net         |
| Larry Zhao         | https://larryzhao.com          |                                                                  | https://larryzhao.com/headimg.png                                                                      | https://feeds.feedburner.com/larryzhao   | friend      |
| Pemp's Blog        | https://pemp.top               |                                                                  | https://pemp.top/images/logo.jpg                                                                       |                                          | friend      |
| SkyWT              | https://skywt.cn               | 热爱与激情永不止息。                                             | https://skywt.cn/icon.png?icon.3my-xl8ahbj0e.png                                                       | https://skywt.cn/rss.xml                 | net         |
| 凡言皆呓               | https://shdong.net/blog/       | A blog of whatever goes                                          | https://shdong.net/wombo.png                                                                           | https://shdong.net/blog/index.xml        | net         |
| Cysime Moflu       | https://blog.cysi.me           | 再不会遇见第二个时光                                             | https://image.glaceon.net/uploads/202205012353016.jpg                                                  | https://blog.cysi.me/index.xml           | net         |
| RK's blog          | https://real-king-ph.github.io | Think N Thought                                                  | https://real-king-ph.github.io/assets/avater.png                                                       | https://real-king-ph.github.io/feed      | net         |
| Garden of Outlier  | https://chlo.is                | Como el viento.                                                  | https://chlo.is/favicon.svg                                                                            |                                          | net         |
| 烫烫烫的记事本     | https://xn--huu92dpwpaa217f909c.top | A place where technology meets imagination.                      | https://cdn.jsdelivr.net/gh/leostudiooo/leostudiooo.cdn/img/avatar.jpg                                 | https://xn--huu92dpwpaa217f909c.top/atom.xml | friend      |
| 山茶花舍           | https://irithys.com            | 吕楪在记录自己的生活                                             | https://irithys.com/img/favicon.svg                                                                    | https://irithys.com/index.xml            | net         |
| 张洪Heo            | https://blog.zhheo.com         | 分享设计与科技生活                                               | https://blog.zhheo.com/img/favicon4.0.webp                                                             | https://blog.zhheo.com/rss.xml           | net         |
| f2h2h1's blog      | https://f2h2h1.github.io       | 覆舟水是苍生泪，不到横流君不知                                   | https://f2h2h1.github.io/avatar.png                                                                    | https://f2h2h1.github.io/rss.xml         | net         |
| 精灵王             | https://www.cnblogs.com/admol   | 博客园文章存档                                                   |                                                                                                        | https://feed.cnblogs.com/blog/u/210313/rss/ | net         |
| Guava’s Blog       | https://www.humbleguava.top    | Guava’s Blog                                                     |                                                                                                        |                                          | lost-friend |
| LoveApple14434的主页 | https://loveapple.space/blog/  | 一条喜欢苹果的水煮鱼                                             | https://loveapple.space/blog/img/machinist.jpg                                                         | https://loveapple.space/blog/rss.xml     | friend      |
| 龙场茶室           | https://blog.peterchen97.cn    | 一只练习时长六年半的 Web 开发练习生，这是他的一些杂文，欢迎交流~ | https://blog.peterchen97.cn/favicon.svg                                                                | https://blog.peterchen97.cn/rss.xml      | net         |
| 土豆的记事簿 | https://20080618.xyz | 一颗与世无争的小土豆 | https://20080618.xyz/assets/uploads/a0fe7f5d-a4e6-4176-8cd3-97a2a808899c.webp | https://20080618.xyz/rss.xml | friend |
| MellowBlog | https://blog.mellowwinds.com | 你好，这里是 MellowBlog | https://blog.mellowwinds.com/icon/icon128.png | | friend |

### 暂无可用地址的历史友链

以下旧域名已被停放或不再展示原站内容，暂不提供可点击入口：

- 小丁的个人博客（`tding.top`）：旧域名已停放。
- itsNekoDeng（`dyfa.top`）：旧域名已变为无关站点。

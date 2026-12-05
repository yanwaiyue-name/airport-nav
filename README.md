# airport-nav · 机场导航

> 📍 **本仓库同步自上游主仓库。** 每周体检与页面部署只在 GitHub Actions 运行，
> 因此**其他镜像上的「最后验证」日期不会自动更新**。

> 低价机场 / 客户端速查 / 新手避坑，一站式导航。**每周自动体检，优先列出能打开的入口；确认失效的保留 ❌ 标记不删，方便你判断它有没有复活。**

共收录 **14** 家低价机场 + **4** 家性价比机场，最近一次体检 **13** 家正常响应、**4** 家受限（403/防护页）、**0** 家未验证、**1** 家失效（2026-12-05）。

## ⚠️ 使用前必读：低价机场能看到什么

> 机场是你的出口，理论上能看到你访问的**域名、时间、流量大小**，部分实现还能看到 DNS 请求和设备特征。HTTPS 保护的是内容，不是"你在访问哪个网站"。
>
> 所以：**工作账号、网银、支付、政务、公司内网**这类操作，不要放在低价机场上做。这不是"这家靠不靠谱"的问题，是这个价位模式下本来就不该托付这些事。
>
> **收录 ≠ 推荐 ≠ 安全背书**。本项目只做两件事：记录入口、记录入口现在还能不能打开。

**可搜索的网页版：**

| 入口 | 地址 | 说明 |
|---|---|---|
| **站内版**（国内推荐） | [docs/index.html](docs/index.html) | 不依赖外部托管，点开即用 |
| GitHub Pages | https://yanwaiyue-name.github.io/airport-nav/ | 界面相同，国内可能较慢 |

## 怎么用（3 步）

1. 看下面表格的「状态」列，优先选 ✅ 存活的；⚠️受限的先当"可能已经停售"处理；
2. 点「名称」进官网，**先买最小周期**（试用/月付）验证速度和稳定性，满意再考虑长周期；
3. 担心域名被封？点「备用」列——多数机场有官方地址发布页或备用域名。

## 低价机场速查表（月付 ≤10 元）

| 名称 | 线路 | 价格 | 流量 | 状态 | 备用 | 最后验证 | 备注 |
|---|---|---|---|---|---|---|---|
| [EF Network](https://666.subef.top) | 未知（含西班牙家宽节点） | 6.9元/100G/月 | 100G/月 | ✅存活(200) | — | 2026-12-05(github-actions) | 价格已下调，性价比尚可。注意：来源仓库已标注「目前端外大量节点无法使用」，务必先小周期试用。 |
| [NanoCloud](https://edu.360buyimg.men) | 直连 | 2元/100G/月（直连档） | 100G/月 | ✅存活(200) | [备用×2](https://edu.yuque.men) | 2026-12-05(github-actions) | 开了多年的老店，5GB 流量免费试用，性价比口碑好。新疆地区可用（直连机场一般可用）。来源仓库含邀请码，已去除。 |
| [三毛机场](https://smjcdh.com) | 直连 | 3元/年（5G/月）起；另有 5元/1200G/月、8元/不限速/月 | 5G/月（3元年付档） | ✅存活(200)<br>📶 节点 18/24 | [备用×1](https://gw-1.xn--ehqx7tcnnope.com) | 2026-12-05(github-actions) | 超低价档代表：年付仅 3 元。直连机场，稳定性一般，域名经常更换，入口以「三毛导航」为准。来源仓库评价：速度尚可、仅供参考。 |
| [动力港](https://xn--tfrza853d44tvst.xyz) | 中转（日本） | 8元/100G/月；30元/100G不限时 | 100G/月 | ✅存活(200)<br>🌐 仅墙外可达 | — | 2026-12-05(github-actions) | 全 1X 计费节点，质量口碑不错；客服处理速度慢；联通/移动友好，电信不友好。 |
| [星河云](https://svip.xingheyun.lol) | 中转 | 1元/16G/月 | 16G/月 | ✅存活(200)<br>→ app4.zhizi8.com | — | 2026-12-05(github-actions) | 小流量低价档，适合轻度使用。⚠️ 2026-10-26 实测：入口 svip.xingheyun.lol 现跳转到 app.zhizi8.com，落地页品牌为「反质子」，页面内无「星河云」字样，疑为换牌/转卖，购买前务必在站内确认品牌，不要再当作星河云直营。 |
| [淘气兔](https://vip.taoqitu.pro) | 中转（日本） | 7.8元/100G/月；42元/800G/月 | 100G/月 | ✅存活(301) | — | 2026-12-05(github-actions) | 签到送流量，稳定性口碑好，来源仓库作者自用一年多；联通/移动友好，电信不友好。 |
| [牛逼机场](https://666.66jc.top) | 直连+中转 | 7.4元/1000G/月；14.9元/3000G/月；24.9元年付/200G/月 | 最高 3000G/月 | ✅存活(200) | [备用×1](https://5.6bcloud.top) | 2026-12-05(github-actions) | 大流量低价档代表。注意：来源仓库 2026 年已标注「目前端外大量节点无法使用」，购买前先用最小周期试用验证。 |
| [秒联云](https://mly01.miaolianyun.my) | 中转 | 5元/50G/月（不定期有折扣） | 50G/月 | ✅存活(200)<br>🌐 仅墙外可达<br>→ mly518.com | — | 2026-12-05(github-actions) | 新机场，来源仓库试评速度和解锁不错；新店注意风险。折扣码见来源仓库，可能失效。 |
| [良心云](https://xn--9kqz23b19z.com) | 直连 | 2元/100G/月 | 100G/月 | ✅存活(200)<br>🌐 仅墙外可达 | — | 2026-12-05(github-actions) | 直连机场，带宽大、性价比高（来源仓库评价）。 |
| [飞兔云](https://xn--9kq10e0y7h.site) | 中转（日本）+直连（内地节点） | 9.9元/118G/月 | 118G/月 | ✅存活(200)<br>→ 301.xn--h5qy75o.vip | — | 2026-12-05(github-actions) | 大型中转机场，80+ 节点，内地直连节点多，稳定性口碑不错；签到送流量。联通/移动友好，电信不友好。 |
| [一元机场](https://xn--4gq62f.com) | 未知 | 低价月付档（以官网为准） | 以官网为准 | ⚠️受限(403)<br>→ xn--1-q07a56pdss.org | [备用×2](https://www.yiyuanjichang.com) | 2026-12-05(github-actions) | GitHub 防失联地址发布页模式开创者（dizhi 仓库约 3k Star）。入口域名常换，体检自动跟随跳转。两个备用入口均已实测可达。 |
| [一分机场](https://xn--4gqx1hgtfdmt.com) | 直连 | 2元/100G/月；6元/1000G/月 | 100G/月 | ⚠️受限(403)<br>🌐 仅墙外可达 | — | 2026-12-05(github-actions) | 直连机场，速度不错，适合下载/备用；新疆地区可用。来源仓库评价：稳定性、解锁一般。 |
| [吹雪云](https://xn--9kqs1lo79d.com) | 直连 | 4元/512G/月 | 512G/月 | ⚠️受限(403) | — | 2026-12-05(github-actions) | 新机场，注册送 7 日 128G 套餐，三网速度口碑不错；新店注意跑路风险，建议先月付。 |
| [山水云](https://sy.wgkzg.com) | 中转 | 4.99元/100G/月；9.99元/200G/月 | 100G/月 | ❌失效 | — | 2026-12-05(github-actions) | 50+ 地区节点，流媒体/ChatGPT 解锁好，晚高峰速度一般。注意：信息来自 2024-11 评测，可能过时。 |

## 性价比机场（月付 10-25 元，稳定性向）

| 名称 | 线路 | 价格 | 流量 | 状态 | 备用 | 最后验证 | 备注 |
|---|---|---|---|---|---|---|---|
| [WY Cloud](https://www.z1z1.xyz) | 腾讯云专线（专线）+ 海外中转 | 18元/100G/月 | 100G/月 | ✅存活(200) | — | 2026-12-05(github-actions) | 120+ 节点，解锁全平台流媒体（Netflix/Disney+/Hulu/HBO Max 等），近期新增大量冷门节点和家宽节点，入口覆盖极广，几乎不会全线崩溃。三网推荐。 |
| [红叶](https://www.xn--qprx60h.site) | 中转（英国/日本，BGP.EIP 高速线路） | 10元/158G/月；另有 19.8元 IPLC 专线档 | 158G/月 | ✅存活(200)<br>🌐 仅墙外可达 | — | 2026-12-05(github-actions) | 注册即送首月 50G 免费套餐，秒开 8K，支持流媒体/GPT 解锁，晚高峰不卡。注意：来源仓库提示近期更换了机场主，建议先月付观察。 |
| [青云梯](https://a22.qytaff01.cc) | 全 IPLC 专线 | 25元/150G/月（年付有折扣，见官网） | 150G/月 | ✅存活(200) | [备用×1](https://ivt01.qytaff.cc) | 2026-12-05(github-actions) | 运营五年的专线机场，原生 IP 解锁各大流媒体，三网优化，智能负载均衡（按本地网络分配入口）。三网推荐。 |
| [KTM Cloud](https://ktmcloud.vip) | 中转 | 14元/2048G/月（约 0.007 元/GB） | 2048G/月 | ⚠️受限(403)<br>🌐 仅墙外可达 | [备用×1](https://ktmcloud.net) | 2026-12-05(github-actions) | 中转机场里单位流量价格很便宜的档位，节点较多，速度中等；三个官网域名互为备用。适合大流量用户。 |

> **状态说明**：✅存活 = 最近一次检测服务器正常响应（2xx/3xx）；⚠️受限 = 服务器有响应但返回 403/429/503 等，通常是 Cloudflare 防护页或站点已停售，**不代表服务还能用**，这类站点要格外谨慎；❓未验证 = 本次检测环境无法判定（DNS 污染/被墙），不一定是死链；❌失效 = 连续两轮 GitHub Actions 检测都无响应（单轮失败先降为❓，避免一次抖动误判死链）。检测只代表**入口可达**，不代表速度与实际可用性。状态后面的 <code>→ 域名</code> 表示入口实际跳到了别的域名（换牌、转卖、停放页都会这样），不代表是官方换域名，看到就先在站内确认品牌再付款。<code>🌐 仅墙外可达</code> 表示墙内直连打不开、走代理才探测到——域名很可能被污染，**你自己在国内直接点会连不上**，需要先有一个能用的代理。`最后验证` 列标注检测日期与来源：`github-actions` = 境外 CI 检测，`local` = 本地预检。<code>📶 节点 x/y</code> 表示本机用 TCP 握手实测的节点存活数——入口能打开不等于节点能用，这一列才是"买了能不能上"的参考；它需要本机有订阅，所以只有部分条目会有。
>
> **数据来源**：公开评测仓库（[kamibababa/cheapairport](https://github.com/kamibababa/cheapairport)、[KaWaIDeSuNe/dijiajichang](https://github.com/KaWaIDeSuNe/dijiajichang)、[KaWaIDeSuNe/xingjiabijichang](https://github.com/KaWaIDeSuNe/xingjiabijichang) 等）与机场官方发布页。来源链接中的邀请码已全部去除，本项目与所列机场无利益关系。
>
> **关于"口碑"两个字的口径**：表里写"速度口碑不错""解锁好""三网推荐"这类话，**全部转述自上面的公开评测仓库，不是本项目实测**。本项目只实测两件事：入口能不能打开（`check_links.ps1`）、以及本机有订阅时的节点能不能握手（`check_nodes.ps1`，结果见 `📶` 标记）。速度、晚高峰表现、解锁能力、是否超售，本项目**没有测、也无法替你测**——不同地区、不同运营商差异极大，唯一可靠的验证方式是自己买最小周期试。
>
> **关于跳转域名**：入口跳到别的域名，可能是官方迁移、可能是转卖、也可能是停放页。本项目只负责把"跳到了哪里"记下来，**不判断那是不是官方**。付款前请在站内确认品牌名、付款主体和客服渠道是否一致。

## 客户端与工具速查

> 💡 **新手直接抄作业**：Windows → Clash Verge Rev；iOS → Shadowrocket；Android → ClashMetaForAndroid。其余按「适合」列对号入座。

| 名称 | 推荐 | 适合 | 平台 | 说明 |
|---|---|---|---|---|
| [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) | ⭐⭐⭐⭐⭐ | 新手首选 | Windows / macOS / Linux | 目前最主流的 Clash 图形客户端，订阅管理、规则、界面都成熟 |
| [v2rayN](https://github.com/2dust/v2rayN) | ⭐⭐⭐⭐ | Windows 老用户 | Windows | 老牌 Windows 客户端，支持 Xray / sing-box 多内核 |
| [FlClash](https://github.com/chen08209/FlClash) | ⭐⭐⭐⭐ | 追求新界面 | Windows / macOS / Linux / Android | 全平台开源 Clash 客户端，界面现代 |
| [ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid) | ⭐⭐⭐⭐⭐ | Android 用户 | Android | MetaCubeX 官方安卓客户端 |
| [sing-box](https://github.com/SagerNet/sing-box) | ⭐⭐⭐ | 开发者 | 全平台（内核） | 新兴通用代理内核，大量新客户端基于它开发 |
| [Hiddify](https://github.com/hiddify/hiddify-app) | ⭐⭐⭐⭐ | 极简用户 | Windows / macOS / Linux / Android / iOS | 对新手友好的一站式客户端，粘贴订阅即可用 |
| [Karing](https://github.com/KaringX/karing) | ⭐⭐⭐⭐ | 进阶用户 | 全平台 | sing-box 系多合一客户端，中文圈常用 |
| [Shadowrocket（小火箭）](https://apps.apple.com/app/shadowrocket/id932747118) | ⭐⭐⭐⭐⭐ | iOS 用户必选 | iOS | iOS 端经典客户端，App Store 付费购买 |
| [subconverter](https://github.com/tindy2013/subconverter) | ⭐⭐⭐ | 高级用户 | 自部署服务/内核 | 老牌订阅格式转换后端（17k+ Star），把各家机场订阅互转为 Clash/sing-box 等格式，可自部署 |
| [Sub-Store](https://github.com/sub-store-org/Sub-Store) | ⭐⭐⭐⭐ | 多订阅管理 | 全平台（前端 + 后端） | 订阅全功能管理工具（10k+ Star，活跃维护）：转换、过滤、重命名、合并、脚本处理 |

> 各客户端的**官方下载直链**（按电脑架构自动选版本，47 款 AI 与网络工具每周体检）见姊妹项目 **[agent-download](https://github.com/yanwaiyue-name/agent-download)**。

## 参考资源与延伸阅读

| 资源 | 类型 | 说明 |
|---|---|---|
| [KaWaIDeSuNe/dijiajichang（低价机场推荐）](https://github.com/KaWaIDeSuNe/dijiajichang) | 评测仓库 | 本项目主要数据源（约 2.2k Star，2026-10 仍活跃维护）：月 10 元以下低价机场逐家评测，含测速/解锁/线路分析专页。来源链接含邀请码，本项目已去除。 |
| [KaWaIDeSuNe/xingjiabijichang（性价比机场推荐）](https://github.com/KaWaIDeSuNe/xingjiabijichang) | 评测仓库 | 同一作者的进阶版（约 1.9k Star，2026-10 仍活跃维护）：10-25 元/月档位，稳定性向机场，逐家有独立测速报告页。 |
| [kamibababa/cheapairport（低价机场推荐 2024）](https://github.com/kamibababa/cheapairport) | 评测仓库 | 2024-11 评测（约 20 Star），部分信息可能过时，收录时逐条标注了时效风险。 |
| [一元机场官方地址发布仓库（yiyuan-jichang/dizhi）](https://github.com/yiyuan-jichang/dizhi) | 官方发布页 | 机场域名被封后从官方发布页找新入口的典型范例（约 3k Star）：整个仓库就是 3 行 README + 最新官网地址。 |
| [节点在线状态实时监控页（dijiajichang 作者维护）](https://proxy.20261917.xyz/probe/) | 状态监控 | 每 10 分钟自动探测各家机场节点在线情况，买之前可以先看一眼实时状态。本项目暂未自建节点级探测，仅测官网入口。 |
| [机场客户端下载地址汇总（dijiajichang 作者维护）](https://proxy.20261917.xyz/guide/clients-download.html) | 客户端下载指南 | 各平台客户端下载入口汇总页，可与本站「客户端速查」互补。 |
| [silascript/ITNotes · Ladder_Note](https://github.com/silascript/ITNotes/blob/main/Ladder/Ladder_Note.md) | 教程笔记 | 个人翻墙笔记（2026-10 仍在更新）：机场域名失效后如何通过导航页找新入口等实战经验。 |
| [GitHub 搜索：机场 推荐](https://github.com/search?q=%E6%9C%BA%E5%9C%BA+%E6%8E%A8%E8%8D%90&type=repositories) | 搜索入口 | 想自己挖新机场/新评测仓库时从这里开始，按 Star 和最近更新排序筛。 |

> 收录标准：仓库经 GitHub API 核实存在且记录 Star/维护状态，网页经 HTTP 实测可达，验证日期见数据文件。

## 新手避坑指南

1. **先看状态列再点链接**：❌ 失效的别浪费时间；❓ 未验证不一定是死链，去「来源」仓库找最新入口。
2. **域名被封 ≠ 跑路**：先去机场的官方地址发布页 / GitHub 仓库 / 官方群找新域名，多数机场会公布备用入口。
3. **先月付，再年付**：低价机场跑路风险普遍高于大机场，月付验证一个月稳定性后再考虑年付。
4. **3 元/年这类超低价当"备用玩具"**：适合当第二备用或尝鲜，不要把重要流量全押在上面。
5. **跑路前兆**：长期不发公告、官方群解散或禁言、支付通道频繁更换、突然大幅清仓促销——占两条以上就该准备备用方案。
6. **多方评测交叉验证**：很多推荐仓库带邀请返利，单一来源的好评可信度要打折。
7. **支付方式**：支持支付宝/微信、有工单系统的相对靠谱；只收虚拟币的要多留心眼。
8. **特殊时期入口更易被封**：提前备好至少两个机场，别把鸡蛋放一个篮子。
9. **隐私常识**：机场能看到你的连接元数据，敏感账号的登录尽量不要走小机场节点。
10. **本页数据每周六自动更新**：看到「最后验证」是很久以前的，谨慎对待。

## 自动体检是怎么做的

- 每周六 11:00（北京时间）GitHub Actions 自动运行 [check_links.ps1](scripts/check_links.ps1)，逐个请求各机场入口（HEAD 优先，站点不支持 HEAD 时退回 GET，带浏览器 UA）；
- 入口打不开时先重试一轮，仍打不开才尝试备用域名；备用域名可用则自动升级为新入口，**旧入口降级为备用域名保留**（不因为一次临时故障就从项目里消失）；
- 判死采用**两振出局**：单轮无响应只降为❓未验证，连续两轮都无响应才标❌失效（本地预检永不判死）；
- 判死前再换两个境外位置复核（[r.jina.ai](https://r.jina.ai) 抓取服务 + [check-host.net](https://check-host.net) 多国节点）：只要有一个地方能拿到响应，本轮仍记❓未验证——**只有美国 runner 访问不到，不代表站点已死**；两边都说看不到或都不可用时，按原规则判死；
- 结果自动写回 [data/airports.json](data/airports.json)，并重新生成本 README 和 [导航网页](https://yanwaiyue-name.github.io/airport-nav/)；
- 网页数据的引用带内容哈希版本号（`data.js?v=xxxxxxxx`），数据一变 URL 就变，避免 Pages 边缘缓存让你看到旧数据。

## 参与贡献

1. Fork 后修改 [data/airports.json](data/airports.json)（新增/修正机场信息），提交 PR；
2. 提交前先本地预检：Windows 双击仓库根目录的 `preflight.cmd`，或直接跑 `./scripts/validate.ps1`——它会检查必填字段、URL 格式、名称重复、日期格式和脚本语法，有问题直接告诉你是第几条哪个字段；
3. 合并后每周六自动体检，也可在 Actions → weekly-check → Run workflow 手动触发；
4. 字段说明：`tier` 档位（低价/性价比，按月付价格划分）；`name` 名称；`entry_url` 官网入口；`backup_domains` 备用入口（地址发布页也算）；`price` 价格档位；`traffic` 流量；`line` 线路类型（直连/中转/专线）；`protocols` 协议；`notes` 备注（写明来源与风险）；`source` 信息来源仓库；`status`/`http_code`/`last_checked`/`checked_from`/`final_url` 由体检脚本维护，人工不用填。

## 免责声明

- 本项目仅汇总公开渠道信息，供个人选择参考；不托管、不代理、不销售任何服务；
- 收录 ≠ 推荐，低价机场跑路风险普遍偏高，请自行判断并小周期试用；
- 请遵守你所在地区的法律法规。
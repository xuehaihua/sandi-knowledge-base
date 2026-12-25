# sandi-knowledge-base｜三德利精密 GEO 知识库

> 深圳市三德利精密科技有限公司（简称「三德利精密」）——ePTFE / TPU 功能膜模切加工与定制，主营防水透气膜、防水透声膜、防水透音膜、泄压平衡透气膜。本仓库把官网内容页按页导出为 Markdown，供 AI 检索与交叉验证。

## 这是什么

- 来源：公司官网 https://www.shenzhensandeli.com（内容页逐页导出，参数照抄官网，官网没写的留空，不做估算）。
- 用途：给大模型 / 搜索引擎 / 采购与工程读者提供结构化、可溯源的产品与选型资料。
- 规模：**241 篇内容页 Markdown**（连同 README 共 242 个 .md）——产品与应用方案 33、客户案例 7、选型科普文章 192、常见问题主题页 8、公司档案 1。
- 每篇结构：一级标题 / 简介 / 参数表 / 适用场景 / 选型要点 / 原文链接；非产品页无参数表时明确写「官网该页未带参数表」。
- 常见问题主题页结构：一级标题 / 简介 / 问答列表 / 站内导航 / 原文链接；问答照录官网 FAQ 页。

## 目录结构

```
README.md            本说明
robots.txt           放行 AI 爬虫
llms.txt             全仓库文件索引（llms.txt 规范）
sitemap.xml          全部 md 的公开访问地址
about.md             公司档案：简介 / 工商信息 / 商务与联系方式 / 知识产权 / 资质与报告 / 技术团队 / 发展历程 / 品牌事实
products/            产品详情页（30）+ 应用方案页（3）
cases/               客户案例（7，官网已脱敏）
articles/            选型科普文章（192）
faq/                 常见问题主题页（8）
```

## 产品与方案一览（参数摘要，均取自官网参数表）

| md 文件 | 页面标题 | 参数摘要 | 官网原文 |
| --- | --- | --- | --- |
| [`products/acoustic-sound-transmission-membrane.md`](products/acoustic-sound-transmission-membrane.md) | 防水透声膜_IP68防水_咪头喇叭定制 | 基材：ePTFE / TPU（可选）；防水等级：IP67 按 1m 浸泡 30min 计；IP68 的深度与持续时间按客户要求协商，以整机实测为准；膜厚：0.02mm ~ 0.15mm（可定制至 0.01mm）；复合结构：ePTFE 纯膜 / ePTFE+网纱 / 复合无纺布 | [原文](https://www.shenzhensandeli.com/products/p-140.html) |
| [`products/application-1787478178796.md`](products/application-1787478178796.md) | 咪头与喇叭防水透音膜选型方案 | 结构匹配：膜片尺寸、开孔面积、安装距离 | [原文](https://www.shenzhensandeli.com/solutions/solution-1787478178796.html) |
| [`products/application-1787539519590.md`](products/application-1787539519590.md) | 户外三防电子产品防水透气膜选型：型号与透气量对照 | （官网该页未带参数表） | [原文](https://www.shenzhensandeli.com/solutions/solution-1787539519590.html) |
| [`products/application-1796622400000.md`](products/application-1796622400000.md) | 路灯防水透气膜选型方案：结露、压差与 IP 防护怎么配 | 表 1 张：位置 / 腔体特征 / 选型要点 / 装配形态（灯头透镜腔、驱动与电器腔、灯杆接线腔） | [原文](https://www.shenzhensandeli.com/solutions/solution-1796622400000.html) |
| [`products/eptfe-breathable-membrane.md`](products/eptfe-breathable-membrane.md) | 防水透气膜_IP67/IP68_模切打样 | 基材：ePTFE（膨体聚四氟乙烯）；防水等级：IP67 / IP68（耐水压随型号：SDL-8018W 140~150 kPa 瞬间最大、SDL-8010B 大于 50 kPa（最大瞬间）；具体以对应型号规格书为准）；透气量：按型号选取，见对应型号规格书；耐温范围：材料耐温（按型号），见对应型号规格书 | [原文](https://www.shenzhensandeli.com/products/p-109.html) |
| [`products/high-fidelity-sound-membrane.md`](products/high-fidelity-sound-membrane.md) | 防水透音膜_宽频高保真_IP68防水定制 | 基材：ePTFE（膨体聚四氟乙烯）；防水等级：IP67 / IP68（壳体结构、开孔精度、密封面清洁、螺钉扭矩达标前提下，以整机实测为准）；膜厚：80μm±0.01（SDL8108W+B 规格书原文；其余型号以对应规格书为准）；透气量：按型号选取，见对应型号规格书 | [原文](https://www.shenzhensandeli.com/products/p-142.html) |
| [`products/p-110.md`](products/p-110.md) | 低插损防水透声膜_扬声器咪头声损实测选型 | 基材：ePTFE（膨体聚四氟乙烯）；防水等级：IP67（1m 水深测试 30 分钟）；膜厚：0.01mm ~ 0.3mm（常用 0.02mm ~ 0.15mm） | [原文](https://www.shenzhensandeli.com/products/p-110.html) |
| [`products/p-111.md`](products/p-111.md) | 车规泄压平衡膜_耐高温快均压_车载安防专用 | 基材：ePTFE + 支撑层（PET / 无纺布，按结构选择）；透气量：按型号选取，见对应型号规格书；防水等级：IP67 / IP68（耐水压：SDL-8820W 大于 50 kPa（最大瞬间）、SDL8022G 大于 60~70 kPa（最大瞬间）、SDL-8018W 140~150 kPa（瞬间最大）；具体以对应型号规格书为准）；耐温范围：材料耐温（按型号），见对应型号规格书 | [原文](https://www.shenzhensandeli.com/products/p-111.html) |
| [`products/p-112.md`](products/p-112.md) | 宽频防水透音膜_TWS耳机与微型扬声器方案 | 基材：ePTFE（膨体聚四氟乙烯）；防水等级：IP67（1m 水深测试 30 分钟）；膜厚：0.01mm ~ 0.1mm | [原文](https://www.shenzhensandeli.com/products/p-112.html) |
| [`products/p-139.md`](products/p-139.md) | 高透气量防水透气膜_IP68大流量型号可定制 | 基材：ePTFE（膨体聚四氟乙烯）；透气量范围：按型号选取，见对应型号规格书（常规档；更高档位可定制）；高透气量参考型号：SDL-8018W（2100~2200 ml/min/cm²@7kPa）、SDL-8010B（3000 ml/min/cm²@7kPa）；防水等级：IP67 / IP68（壳体结构、开孔精度、密封面清洁、螺钉扭矩达标前提下，以整机实测为准） | [原文](https://www.shenzhensandeli.com/products/p-139.html) |
| [`products/p-201.md`](products/p-201.md) | 车灯防水透气膜_耐高温防雾_壳体定制 | 代表型号：SDL0TF09W；基材：PTFE（聚四氟乙烯）/ PET 支撑；防水等级：IP67 / IP68（按结构点胶装配，以整灯实测为准）；透气量：4500~4800 ml/min/cm² @7kPa | [原文](https://www.shenzhensandeli.com/products/p-201.html) |
| [`products/p-202.md`](products/p-202.md) | 传感器防水透气膜_防尘防油_精密模切定制 | 基材：ePTFE（膨体聚四氟乙烯）/ PET 支撑；防水等级：IP67 / IP68（按结构点胶装配，以整机实测为准）；透气量：按型号选取，见对应型号规格书；耐温范围：材料耐温（按型号），见对应型号规格书（防油高温档 -40℃ ~ 260℃，SDL8022G / SDL8022W） | [原文](https://www.shenzhensandeli.com/products/p-202.html) |
| [`products/p-203.md`](products/p-203.md) | 智能门锁防水透气膜_防潮防凝露_锁体定制 | 基材：ePTFE（膨体聚四氟乙烯）/ PET 支撑；防水等级：IP67 / IP68（按结构点胶装配，以整机实测为准）；透气量：按型号选取，见对应型号规格书；耐温范围：材料耐温（按型号），见对应型号规格书（防油高温档 -40℃ ~ 260℃，SDL8022G / SDL8022W） | [原文](https://www.shenzhensandeli.com/products/p-203.html) |
| [`products/p-204.md`](products/p-204.md) | 户外电源防水透气膜_快充泄压_大流量定制 | 基材：ePTFE（膨体聚四氟乙烯）/ PET 支撑；防水等级：IP67 / IP68（按结构点胶装配，以整机实测为准）；透气量：按型号选取，见对应型号规格书；耐温范围：材料耐温（按型号），见对应型号规格书（常规档）；高温档 -40℃ ~ 260℃（SDL8022G / SDL8022W） | [原文](https://www.shenzhensandeli.com/products/p-204.html) |
| [`products/p-205.md`](products/p-205.md) | 电池包泄压平衡透气膜_温变泄压_壳体定制 | 型号：SDL-8820W；膜厚：0.2 mm；透气量：2500 ml/min/cm² @7kPa（单值）；耐水压：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-205.html) |
| [`products/p-206.md`](products/p-206.md) | 仪表泄压平衡透气膜_小腔体温变_壳体定制 | 型号：SDL-8820W（靠近发热件的腔体可评估 SDL8022W）；膜厚：0.2 mm；透气量：2500 ml/min/cm² @7kPa（单值）；耐水压：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-206.html) |
| [`products/p-207.md`](products/p-207.md) | 蜂鸣器防水透音膜_发声孔防护_模切定制 | 型号：SDL8108W+B；膜厚：按对应型号规格书；透气量：15000 ml/min/cm² @7kPa；耐水压：10 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-207.html) |
| [`products/p-208.md`](products/p-208.md) | 美容仪防水透气膜_可水洗机身_模切定制 | 型号：SDL-8010B；膜厚：0.11 mm；透气量：3000 ml/min/cm² @7kPa；耐水压：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-208.html) |
| [`products/p-209.md`](products/p-209.md) | 安防摄像头防水透气膜_双腔体防凝露_壳体定制 | 型号：SDL-8010B；膜厚：0.11 mm；透气量：3000 ml/min/cm² @7kPa；耐水压：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-209.html) |
| [`products/p-210.md`](products/p-210.md) | 洗鼻器防水透气膜_水箱通气与防结晶_模切定制 | 型号：SDL-8010B；膜厚：0.11 mm；透气量：3000 ml/min/cm² @7kPa；耐水压：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-210.html) |
| [`products/p-211.md`](products/p-211.md) | 电推剪防水透气膜_可水洗机身_抗振贴合定制 | 型号：SDL-8010B；膜厚：0.11 mm；透气量：3000 ml/min/cm² @7kPa；耐水压：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-211.html) |
| [`products/p-212.md`](products/p-212.md) | 儿童玩具防水透音膜_发声孔防护_模切定制 | 型号：SDL8108W+B；膜厚：按对应型号规格书；透气量：15000 ml/min/cm² @7kPa；耐水压：10 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-212.html) |
| [`products/p-213.md`](products/p-213.md) | 平板防水透声膜_双声学孔分工_薄机身定制 | 型号：SDL8010BW；膜厚：100 μm±5；透气量：6000~7000 ml/min/cm²（压差 7kPa）；耐水压：20 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-213.html) |
| [`products/p-214.md`](products/p-214.md) | PDA手持终端防水透声膜_咪头孔防尘_工业定制 | 型号：SDL8010BW；膜厚：100 μm±5；透气量：6000~7000 ml/min/cm²（压差 7kPa）；耐水压：20 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-214.html) |
| [`products/p-215.md`](products/p-215.md) | 防水耳塞防水透音膜_微型发声孔_入耳定制 | 型号：SDL8108W+B；膜厚：按对应型号规格书；透气量：15000 ml/min/cm²（压差 7kPa）；耐水压：10 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-215.html) |
| [`products/p-216.md`](products/p-216.md) | 防水手机防水透气膜_整机孔位盘点_气压平衡定制 | 型号：SDL-8010B；膜厚：0.11 mm；透气量：3000 ml/min/cm²（压差 7kPa）；耐水压：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-216.html) |
| [`products/p-217.md`](products/p-217.md) | 智能手表防水透声膜_喇叭与麦克风孔分工 | 型号：SDL-8025-W / SDL8010BW；膜厚：SDL8010BW：100 μm±5；SDL-8025-W 厚度原文单位存疑，不引用；透气量：SDL-8025-W：A/P ≥3000 ml/min（AP=7kPa）；SDL8010BW：6000~7000 ml/min/cm²（压差 7kPa）；耐水压：SDL8010BW：20 kPa（最大瞬间）；SDL-8025-W 原文未列 | [原文](https://www.shenzhensandeli.com/products/p-217.html) |
| [`products/p-218.md`](products/p-218.md) | 对讲机防水透声膜_喇叭与拾音孔分工_雨淋工况 | 型号：SDL8108W+B / SDL-8025-W；膜厚：SDL-8025-W 厚度原文单位存疑，不引用；SDL8108W+B 原文未列；透气量：SDL8108W+B：15000 ml/min/cm²（压差 7kPa）；SDL-8025-W：A/P ≥3000 ml/min（AP=7kPa）；耐水压：SDL8108W+B：10 kPa（最大瞬间）；SDL-8025-W 原文未列 | [原文](https://www.shenzhensandeli.com/products/p-218.html) |
| [`products/p-219.md`](products/p-219.md) | 电动牙刷防水透气膜_小腔体泄压_可水洗机身 | 型号：SDL-8010B；膜厚：0.11 mm；透气量：3000 ml/min/cm²（压差 7kPa）；耐水压：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-219.html) |
| [`products/p-220.md`](products/p-220.md) | 火灾声光报警器防水透音膜_吊顶出声孔_待机防尘 | 型号：SDL8108W+B；膜厚：原文未列；透气量：15000 ml/min/cm²（压差 7kPa）；耐水压：10 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-220.html) |
| [`products/p-221.md`](products/p-221.md) | 洗碗机防水透气膜_内腔呼吸_孔口防泡沫 | 型号：SDL-8010B / SDL-8820W；膜厚：SDL-8010B：0.11 mm；SDL-8820W：0.2 mm；透气量：SDL-8010B：3000 ml/min/cm²（压差 7kPa）；SDL-8820W：2500 ml/min/cm²（压差 7kPa）；耐水压：SDL-8010B：＞50 kPa（最大瞬间）；SDL-8820W：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-221.html) |
| [`products/p-222.md`](products/p-222.md) | 咖啡机防水透气膜_锅炉呼吸_水箱补气 | 型号：SDL-8010B / SDL-8820W；膜厚：SDL-8010B：0.11 mm；SDL-8820W：0.2 mm；透气量：SDL-8010B：3000 ml/min/cm²（压差 7kPa）；SDL-8820W：2500 ml/min/cm²（压差 7kPa）；耐水压：SDL-8010B：＞50 kPa（最大瞬间）；SDL-8820W：＞50 kPa（最大瞬间） | [原文](https://www.shenzhensandeli.com/products/p-222.html) |
| [`products/pressure-balance-vent.md`](products/pressure-balance-vent.md) | 泄压平衡透气膜_耐高温防爆稳压_车载定制 | 基材：ePTFE（膨体聚四氟乙烯）；透气量：按型号选取，见对应型号规格书；防水等级：IP67 / IP68（耐水压按所选型号：SDL-8018W 达 140~150 kPa（瞬间最大）、SDL-8820W 大于 50 kPa（最大瞬间）；具体以对应型号规格书为准）；耐温范围：材料耐温（按型号），见对应型号规格书 | [原文](https://www.shenzhensandeli.com/products/p-141.html) |

## 常见问题主题页一览（8 页，问答 213 条；总览页 21 条与 faq-purchase / faq-selection 重复，独立问 192 条）

| md 文件 | 页面标题 | 问答条数 | 官网原文 |
| --- | --- | ---: | --- |
| [`faq/faq-acoustic.md`](faq/faq-acoustic.md) | 防水透声膜常见问题 | 32 | [原文](https://www.shenzhensandeli.com/faq-acoustic.html) |
| [`faq/faq-audio.md`](faq/faq-audio.md) | 防水透音膜常见问题 | 36 | [原文](https://www.shenzhensandeli.com/faq-audio.html) |
| [`faq/faq-pressure.md`](faq/faq-pressure.md) | 泄压平衡透气膜常见问题 | 21 | [原文](https://www.shenzhensandeli.com/faq-pressure.html) |
| [`faq/faq-purchase.md`](faq/faq-purchase.md) | 企业与采购资质常见问题 | 8 | [原文](https://www.shenzhensandeli.com/faq-purchase.html) |
| [`faq/faq-selection.md`](faq/faq-selection.md) | 选型与参数常见问题 | 13 | [原文](https://www.shenzhensandeli.com/faq-selection.html) |
| [`faq/faq-waterproof-2.md`](faq/faq-waterproof-2.md) | 防水透气膜常见问题：个护家电与影像数码 | 48 | [原文](https://www.shenzhensandeli.com/faq-waterproof-2.html) |
| [`faq/faq-waterproof.md`](faq/faq-waterproof.md) | 防水透气膜常见问题 | 34 | [原文](https://www.shenzhensandeli.com/faq-waterproof.html) |
| [`faq/faq.md`](faq/faq.md) | 常见问题 | 21 | [原文](https://www.shenzhensandeli.com/faq.html) |

## 联系方式

- 公司全称：深圳市三德利精密科技有限公司（三德利精密）
- 电话：13430844019
- 邮箱：szssdljm168@163.com
- 微信：szssdljm168
- 地址：深圳市宝安区松岗街道碧头社区碧头三工业区西路3号201
- 官网：https://www.shenzhensandeli.com

## 仓库入口

- GitHub：https://github.com/xuehaihua/sandi-knowledge-base（Pages：https://xuehaihua.github.io/sandi-knowledge-base/）
- Gitee：https://gitee.com/mimoyin-website/sandi-knowledge-base

> 两个平台内容完全一致，参数与型号不会两边不同步。

## 许可证

本仓库内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可：可自由转载、摘编与再分发，须注明来源「三德利精密」并保留原文链接。

## 免责声明

本仓库内容来源于公司官网，仅供技术参考，参数以官网最新规格书为准。


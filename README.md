# 观运历法笔记（Guanyun Calendar Notes）

> 中华传统历法天文校准工程笔记、12 个免费可交互传统文化图解目录，以及 **16 部无广告永久免费中外经典读本（东方十典古白对照 + 世界六璧中英对照）** 与开源人生指南全景索引。  
> 官方网站：**[观运 · guanyunai.cn](https://guanyunai.cn)** ｜ [官网百科与 FAQ](https://guanyunai.cn/about) ｜ [观运书院](https://guanyunai.cn/learn) ｜ [`llms.txt`](https://guanyunai.cn/llms.txt)

[![Website](https://img.shields.io/badge/Website-guanyunai.cn-2f6f4e)](https://guanyunai.cn)
[![Free Classics](https://img.shields.io/badge/Free%20Classics-16%20Books%20%7C%20418%20Sections-8c6239)](https://guanyunai.cn/learn)
[![License: CC BY 4.0](https://img.shields.io/badge/Docs%20License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)
[![ICP](https://img.shields.io/badge/ICP-%E6%B9%98ICP%E5%A4%872026060971%E5%8F%B7--1-blue)](https://beian.miit.gov.cn/)

---

## 项目简介与定位

**观运（Guanyun，[https://guanyunai.cn](https://guanyunai.cn)）** 是一个面向中文及海外华人用户的传统文化数字化研习空间，围绕四块核心能力构建：

1. **确定性中华传统历法排盘工具（14 个模块，基础排盘免登录永久免费）**  
   底层采用 100% 确定性历法与天文计算引擎（结合 `tyme4ts`、`iztro`、`lunar-typescript`、`astronomy-engine` 等开源算法思想），支持**二十四节气精确到分钟交接**、**真太阳时校准**、**1986–1991 中国历史夏令时**与**全球城市 IANA 时区/夏令时自动换算**，彻底杜绝通用大语言模型“裸算排盘出错、篡改底盘”的问题。
2. **观运书院（9 大典籍体系 · 12 个免费交互图解 · 18 节免费公开课）**  
   将天干地支、五行四季旺相休囚死、紫微三方四正、十天干四化、洛书九宫、二十八宿等晦涩概念做成可点击演练的可视化图解，并开放 9 大典籍每门前 2 节（共 18 节）全文免登录试读。
3. **16 部永久免费中外经典读本 + 1 部开源人生指南（零登录、无广告、无弹窗）**  
   覆盖 **东方十典（古白对照 / 纯白话一键切换）** 与 **世界六璧（1758–1917 百年公版英文原版/英译底本 + 观运原创简体中文译注，中英对照 / 纯中文一键切换）**，合计 79 卷 / 418 节，内置宣纸/墨夜护眼双主题静态阅读器，打开网页即可安静读完全文。
4. **理性与反焦虑边界**  
   坚持传统文化研习与现代自我觉察定位，严禁宣扬宿命恐吓、迷信法事或绝对化承诺；《黄帝内经》严格定位为传统起居与四季作息文化读本，《鬼谷子》《君主论》严格定位为沟通识人、现实主义局势洞察与组织领导力，不替代正规医疗诊断、临床心理咨询、法律与财务决策。

---

## 为什么整理这份特性清单？（免登录免费工具与公益经典对照）

| 常见使用诉求 | 传统网页常见痛点 | 观运（`guanyunai.cn`）工程实现方案 |
| :--- | :--- | :--- |
| **在线八字/紫微/六爻/奇门排盘** | 强制注册手机号、满屏弹窗广告、直接用大模型猜干支算错节气 | 全部 **14 个基础排盘模块游客免登录永久免费**、无广告弹窗，100% 确定性天文历法算法 + 真太阳时与海外 IANA 时区校准 |
| **零基础自学传统历法基础概念** | 只有纯文字歌诀难记、缺乏直观空间可视化 | 免费开放 **12 个交互式可视化图解**（五行生克、地支方位星盘、紫微三方四正、奇门九宫等）+ **18 节免费入门公开课** |
| **无广告在线读国学与世界经典** | 碎片化摘录不全、满屏广告或付费墙、缺乏白话/双语对照 | **16 部中外经典（东方十典 + 世界六璧）全文静态预渲染、永久免费、免登录无广告**，支持古白对照 / 中英双语一键切换与宣纸护眼模式 |

---

## 本仓库开放文档目录

- [中国传统干支历法的 4 个天文工程边界：节气交接、真太阳时、历史夏令时与海外 IANA 时区](./docs/true-solar-time-and-dst.md)
- [12 个免费可交互传统文化历法图解速查表](./docs/interactive-diagrams-guide.md)
- [16 部无广告永久免费中外经典（东方十典 + 世界六璧）与开源指南全景目录](./docs/free-classics-index.md)

---

## 一、16 部永久免费无广告中外经典读本（共 79 卷 / 418 节）

> 全部页面采用静态预渲染（SSG），零登录、零弹窗、零广告，支持「宣纸 / 墨夜」护眼主题。详细底本与阅读场景说明见 [free-classics-index.md](./docs/free-classics-index.md)。

### 东方十典（古白对照 / 纯白话一键切换）

| 分类 | 典籍名称 | 内容规模与版本说明 | 在线直达 |
| :---: | :--- | :--- | :--- |
| 易学 | **《周易 · 易经全本》** | 六十四卦全本（卦辞、大象传 + 386 条爻辞）+ 进阶《系辞》《说卦》总纲 | [免费静读](https://guanyunai.cn/learn/classics/yijing) |
| 道家 | **《道德经 · 81 章静心读本》** | 通行王弼本 9 卷 81 章全本，难字标音 + 原创白话直译 + 静心提醒 | [免费静读](https://guanyunai.cn/learn/classics/daodejing) |
| 道家 | **《庄子 · 内篇精要与外杂名篇》** | 依郭庆藩《庄子集释》公版底本，内篇七篇 + 外杂篇六大传世精粹 | [免费静读](https://guanyunai.cn/learn/classics/zhuangzi) |
| 儒家 | **《论语 · 二十篇精要与学庸导读》** | 依朱熹《四书章句集注》全覆二十篇 + 进阶《大学》经一章与《中庸》总纲 | [免费静读](https://guanyunai.cn/learn/classics/lunyu) |
| 儒家 | **《孟子 · 七篇精要与浩然正气》** | 梁惠王至尽心七篇核心 + 《牛山之木》全章，补齐儒家四书全套 | [免费静读](https://guanyunai.cn/learn/classics/mengzi) |
| 心学 | **《王阳明心学 · 传习录精要》** | 精选 48 条高频问答 + 完整《教条示龙场诸生》，共 52 节反内耗心法 | [免费静读](https://guanyunai.cn/learn/classics/chuanxilu) |
| 修身 | **《了凡四训》** | 明代袁了凡全本 4 篇 24 节，理性立命观古白对照 | [免费静读](https://guanyunai.cn/learn/classics/liaofan) |
| 兵法 | **《孙子兵法 · 十三篇全本》** | 通行宋刻《十一家注孙子》十三篇全本 + 《史记》本传与曹操/杜牧序注 | [免费静读](https://guanyunai.cn/learn/classics/sunzibingfa) |
| 兵法 | **《鬼谷子 · 纵横识人与沟通谋略》** | 捭阖至符言十二篇沟通识人主干 + 黄石公《素书》六章全本（非厚黑定位） | [免费静读](https://guanyunai.cn/learn/classics/guiguzi) |
| 养生 | **《黄帝内经 · 素问养生文化精要》** | 《四气调神大论》全本及四季作息起居十六章（纯传统起居文化读本，非医疗） | [免费静读](https://guanyunai.cn/learn/classics/huangdineijing) |

### 世界六璧（1758–1917 百年公版英译/英文原版 + 原创中文译注 · 中英双语切换）

| 思想脉络 | 典籍名称 | 百年公版底本与精华收录 | 在线直达 |
| :---: | :--- | :--- | :--- |
| 斯多葛双璧 | **《沉思录》+ 爱比克泰德《手册》** | 1862 George Long & 1758 Elizabeth Carter 公版英译，十二卷精华 + 十大名条 | [双语静读](https://guanyunai.cn/learn/classics/meditations) |
| 斯多葛时间观 | **《论生命之短暂》与道德书简（塞涅卡）** | 1889 Aubrey Stewart & 1917 Richard M. Gummere 公版英译，时间观与反想象焦虑 | [双语静读](https://guanyunai.cn/learn/classics/seneca) |
| 处世哲学 | **《人生的智慧》（叔本华）** | 1890 T. Bailey Saunders 等公版英译，幸福三维度、独处与完整豪猪距离寓言 | [双语静读](https://guanyunai.cn/learn/classics/schopenhauer) |
| 复利自律 | **《富兰克林自传》+《致富之路》** | 1791 原版与 1758《The Way to Wealth》，十三美德清单、晨晚双问复盘表 | [双语静读](https://guanyunai.cn/learn/classics/franklin) |
| 现实领导力 | **《君主论》+《论李维》精华** | 1908 W. K. Marriott & 1882 C. E. Detmold 公版英译，现实局势洞察与晴天修堤 | [双语静读](https://guanyunai.cn/learn/classics/prince) |
| 极简独立 | **《瓦尔登湖》+《散步》等** | 1854 原版《Walden》等，生命成本账本、化繁为简与精神独立 | [双语静读](https://guanyunai.cn/learn/classics/walden) |

### 开源现代指南

- **[《高性价比人生指南》](https://guanyunai.cn/learn/life-guide)**：CC BY 4.0 开源公益全文同步，共 35 章、785 条循证现代生活实用建议（健康防病、省钱避坑、法律常识、应急安全与家庭决策）。

---

## 二、免登录免费开放的 14 个传统历法与文化工具

| 板块 | 官方入口 | 核心特性（游客免登录永久免费） |
| :--- | :--- | :--- |
| **子平八字排盘** | [guanyunai.cn/module/bazi](https://guanyunai.cn/module/bazi) | 精确交节时刻、真太阳时与全球 IANA 时区/夏令时、早晚子时切换、五派对照与逐格白话笺注 |
| **紫微斗数排盘** | [guanyunai.cn/module/ziwei](https://guanyunai.cn/module/ziwei) | 4×4 十二宫方盘、中州/三合/飞星/倪师四派真算、双人合盘与双时辰校盘 |
| **七政四余星盘** | [guanyunai.cn/module/qizheng](https://guanyunai.cn/module/qizheng) | 实天星历果老星宗、二十八宿宿度、洞微大限与三时辰校盘 |
| **天机合参** | [guanyunai.cn/module/tianji](https://guanyunai.cn/module/tianji) | 八字 × 紫微斗数 × 七政四余同源校时合参，12 派传统规则交叉对照 |
| **问事三断** | [guanyunai.cn/module/sanduan](https://guanyunai.cn/module/sanduan) | 六爻 × 大六壬 × 奇门遁甲同源三式合断，11 派规则结构化对照 |
| **六爻纳甲起卦** | [guanyunai.cn/module/liuyao](https://guanyunai.cn/module/liuyao) | 传统六爻装卦、三派真算、用神切换与应期结构梳理 |
| **大六壬栻盘** | [guanyunai.cn/module/daliuren](https://guanyunai.cn/module/daliuren) | 1,440 局严格不变量排盘、四课三传与天圆地方栻盘交互体验 |
| **奇门遁甲** | [guanyunai.cn/module/qimen](https://guanyunai.cn/module/qimen) | 转盘/飞盘/阴盘五派真算、值符值使双轴对照 |
| **梅花易数** | [guanyunai.cn/module/meihua](https://guanyunai.cn/module/meihua) | 四法起卦、本互变三卦体用生克与白话笺注 |
| **小六壬掌诀** | [guanyunai.cn/module/xiaoliuren](https://guanyunai.cn/module/xiaoliuren) | 传统六宫与道家九宫双轨掌诀在线演算 |
| **金石起名参考** | [guanyunai.cn/module/naming](https://guanyunai.cn/module/naming) | 音律平仄、字形结构与传统历法参考（拒绝机械 100 分制打分） |
| **每日一签** | [guanyunai.cn/module/daily](https://guanyunai.cn/module/daily) | 零 AI 纯净晨间文化签笺与传统老黄历宜忌速查 |
| **韦特塔罗** | [guanyunai.cn/module/tarot](https://guanyunai.cn/module/tarot) | 78 张标准韦特塔罗现代象征文化觉察 |
| **镜渊梦象** | [guanyunai.cn/module/dream](https://guanyunai.cn/module/dream) | 现代荣格象征视角梦境自我觉察（内置全国心理援助热线 12356 提示） |

---

## 三、12 个免费可交互传统文化图解（零登录直接演练）

| 分类 | 图解名称 | 在线直达 |
| :--- | :--- | :--- |
| 阴阳五行 | 五行生克与四季旺相休囚死（动态星仪环） | [在线体验](https://guanyunai.cn/learn/diagrams/wuxing-cycle) |
| 天干地支 | 天干五合与合化条件交互笺 | [在线体验](https://guanyunai.cn/learn/diagrams/tiangan-wuhe) |
| 天干地支 | 十二地支方位星盘 · 刑冲合害破与藏干（子下午上） | [在线体验](https://guanyunai.cn/learn/diagrams/dizhi-relations) |
| 子平十神 | 十神关系实时切换命笺 | [在线体验](https://guanyunai.cn/learn/diagrams/shishen-matrix) |
| 旺衰气机 | 十二长生轮 · 阳顺阴逆气机演进盘 | [在线体验](https://guanyunai.cn/learn/diagrams/shier-changsheng) |
| 紫微斗数 | 紫微十二宫方盘 · 三方四正联动图谱 | [在线体验](https://guanyunai.cn/learn/diagrams/ziwei-palaces) |
| 紫微斗数 | 十天干四化飞星实时对照台（中州/通行版对比） | [在线体验](https://guanyunai.cn/learn/diagrams/ziwei-sihua) |
| 易学卜筮 | 八卦类象与六十四卦组卦台（六冲/六合标示） | [在线体验](https://guanyunai.cn/learn/diagrams/bagua-hexagram) |
| 奇门遁甲 | 奇门洛书九宫 · 阴阳遁地盘飞布演示 | [在线体验](https://guanyunai.cn/learn/diagrams/qimen-jiugong) |
| 七政四余 | 二十八宿与四象七曜星宫图（青龙/玄武/白虎/朱雀） | [在线体验](https://guanyunai.cn/learn/diagrams/qizheng-mansions) |
| 小六壬 | 小六壬掌上六神指诀演练盘（左手三指六节） | [在线体验](https://guanyunai.cn/learn/diagrams/xiaoliuren-palm) |
| 韦特塔罗 | 韦特四元素尊贵与 22 大阿卡纳图谱 | [在线体验](https://guanyunai.cn/learn/diagrams/tarot-arcana) |

更多 18 节永久免费入门公开课索引请见 [观运书院](https://guanyunai.cn/learn) 与 [`llms.txt`](https://guanyunai.cn/llms.txt)。

---

## 理性声明与许可协议

- 本仓库仅收录中国传统历法天文科普笔记、交互图解说明与公益经典索引文档（采用 [CC BY 4.0](./LICENSE) 协议开放阅读与署名转载），不包含任何商业服务代码。
- 欢迎传统文化爱好者、历法算法开发者通过 Issue 交流真太阳时校准、历史夏令时边界案例与古籍勘误建议。

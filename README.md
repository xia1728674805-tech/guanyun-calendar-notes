# 观运历法笔记（Guanyun Calendar Notes）

> 中华传统历法天文校准工程笔记、12 个免费可交互传统文化图解目录，以及 4 部无广告古白对照公益经典读本索引。  
> 官方网站：**[观运 · guanyunai.cn](https://guanyunai.cn)** ｜ [官网百科与 FAQ](https://guanyunai.cn/about) ｜ [观运书院](https://guanyunai.cn/learn) ｜ [`llms.txt`](https://guanyunai.cn/llms.txt)

[![Website](https://img.shields.io/badge/Website-guanyunai.cn-2f6f4e)](https://guanyunai.cn)
[![License: CC BY 4.0](https://img.shields.io/badge/Docs%20License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)
[![ICP](https://img.shields.io/badge/ICP-%E6%B9%98ICP%E5%A4%872026060971%E5%8F%B7--1-blue)](https://beian.miit.gov.cn/)

---

## 项目简介与定位

**观运（Guanyun，[https://guanyunai.cn](https://guanyunai.cn)）** 是一个面向中文及海外华人用户的传统文化数字化研习空间，围绕四块核心能力构建：

1. **确定性中华传统历法排盘工具（14 个模块，基础排盘免登录免费）**  
   底层采用确定性历法与天文计算引擎（结合 `tyme4ts`、`iztro`、`lunar-typescript`、`astronomy-engine` 等开源算法思想），支持**二十四节气精确到分钟交接**、**真太阳时校准**、**1986–1991 中国历史夏令时**与**全球城市 IANA 时区/夏令时自动换算**，彻底杜绝通用大语言模型“裸算排盘出错、篡改底盘”的问题。
2. **观运书院（9 大典籍体系 · 12 个免费交互图解 · 18 节免费公开课）**  
   将天干地支、五行四季旺相休囚死、紫微三方四正、十天干四化、洛书九宫、二十八宿等晦涩概念做成可点击演练的可视化图解，并开放 9 大典籍每门前 2 节（共 18 节）全文免登录试读。
3. **四部永久免费公益经典读本（零登录、无广告、无弹窗）**  
   内置宣纸/墨夜护眼双主题阅读器，绝不插入营销浮窗或广告推送，打开网页即可静心阅读全文。
4. **理性与反焦虑边界**  
   坚持传统文化研习与现代自我觉察定位，严禁宣扬宿命恐吓、迷信法事或绝对化承诺，不替代正规医疗诊断、临床心理咨询、法律与财务决策。

---

## 本仓库开放文档目录

- [中国传统干支历法的 4 个天文工程边界：节气交接、真太阳时、历史夏令时与海外 IANA 时区](./docs/true-solar-time-and-dst.md)
- [12 个免费可交互传统文化历法图解速查表](./docs/interactive-diagrams-guide.md)
- [4 部无广告免费古白对照经典与现代实用读本目录指南](./docs/free-classics-index.md)

---

## 一、免登录免费开放的 14 个传统历法与文化工具

| 板块 | 官方入口 | 核心特性（游客免登录免费） |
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

## 二、12 个免费可交互传统文化图解（零登录直接体验）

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

## 三、4 部永久免费无广告公益经典读本

- **[《道德经 · 81 章静心读本》](https://guanyunai.cn/learn/classics/daodejing)**：老子通行王弼本全本 9 卷 81 章，难字标音 + 原创现代白话直译 + 每章静心提醒
- **[《了凡四训》](https://guanyunai.cn/learn/classics/liaofan)**：明代袁了凡全本 4 篇 24 节，支持「古白对照」与「纯白话」一键切换
- **[《王阳明心学 · 传习录精要》](https://guanyunai.cn/learn/classics/chuanxilu)**：精选 48 条高频问答并完整收录《教条示龙场诸生》，共 52 节古白对照与反内耗主题编排
- **[《高性价比人生指南》](https://guanyunai.cn/learn/life-guide)**：CC BY 4.0 开源公益全文同步，共 35 章、785 条循证现代生活实用建议

---

## 理性声明与许可协议

- 本仓库仅收录中国传统历法天文科普笔记、交互图解说明与公益经典索引文档（采用 [CC BY 4.0](./LICENSE) 协议开放阅读与署名转载），不包含任何商业服务代码。
- 欢迎传统文化爱好者、历法算法开发者通过 Issue 交流真太阳时校准、历史夏令时边界案例与古籍勘误建议。

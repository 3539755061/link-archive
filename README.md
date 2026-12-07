# 链接归档 · 16 条条目（15 条 + 追加 1 条）的原文、归纳与译文

2026-11-13 抓取归档。**原文照抄 + 中文归纳 + 可信度核验 + 外文翻译 + 分类**。2026-11-22 起在同一仓库内追加课程与笔记页面（见下方入口表）。

## 入口

| 页面 | 内容 | 链接 |
| --- | --- | --- |
| 仓库门面 | 卡片式入口，一屏列出全部页面 | [index.html](https://3539755061.github.io/link-archive/) |
| 阅读版（推荐） | 16 条链接合成一页，固定行距 1.9、每行 ≤38 字 | [archive.html](https://3539755061.github.io/link-archive/archive.html) |
| PDF 版 | 同一份内容，约 56 页，排版不跑版 | [archive.pdf](https://3539755061.github.io/link-archive/archive.pdf) |
| 吴恩达《机器学习专项课程》音轨转写版 | 105 讲，按课程、周、讲编排，每段带时间戳 | [ml-specialization/lectures/index.html](https://3539755061.github.io/link-archive/ml-specialization/lectures/index.html) |
| 吴恩达《机器学习专项课程》字幕重制版 | 105 讲全，画面硬字幕 OCR + 关键帧截图 | [ml-specialization/字幕重制版/index.html](https://3539755061.github.io/link-archive/ml-specialization/%E5%AD%97%E5%B9%95%E9%87%8D%E5%88%B6%E7%89%88/index.html) |
| 吴恩达《深度学习专项课程》字幕重制版 | 184 讲全（第一至第五门），画面硬字幕 OCR + 关键帧截图 | [dl-specialization/字幕重制版/index.html](https://3539755061.github.io/link-archive/dl-specialization/%E5%AD%97%E5%B9%95%E9%87%8D%E5%88%B6%E7%89%88/index.html) |
| 吴恩达 2014 机器学习课程中文笔记 | 十周 113 节，黄海广整理，公式与配图本地化 | [ml2014-notes/index.html](https://3539755061.github.io/link-archive/ml2014-notes/index.html) |
| 课程字幕合集 | 25 门课、2423 讲，中英双语字幕 | [course-subtitles/index.html](https://3539755061.github.io/link-archive/course-subtitles/index.html) |

线上访问：<https://3539755061.github.io/link-archive/>

## 这份归档里有什么

15 条链接（外加 1 条追加的 16 号）按**内容的功能角色**分四类：A、B 是论文，C 是产品与行业，D 是视频学习（论文与视频分开统计）：

| 类 | 名称 | 条数 |
|---|---|---|
| A | 论文｜多模态情感识别与推理 | 5 |
| B | 论文｜心理健康检测与咨询对话 | 5 |
| C | 产品与行业｜情感陪伴市场与乱象 | 2 |
| D | 视频学习｜课程、论文讲解、视频号 | 4 |

15 条链接实际对应 9 篇不同论文（05 与 14 都覆盖 ICLR 的 HitEmotion/TMPO）、2 条产品/行业内容、3 条视频（12 号 146 P 机器学习课程、13 号 GNN 精读、01 号视频号内容未获取）；另有 16 号（2026-11-14 追加）为吴恩达《AI For Everyone》官方版 1.2 单集。

## 阅读版的做法

- **固定行距 1.9**，正文栏宽固定 **38em**（中文一行 34–38 字）。栏宽用 `em`，所以字号随窗口变化时每行字数不变。
- **自适应**：≥1180px 两栏（目录吸顶左侧）；窄屏目录回到顶部；<760px 手机布局（安全区、目录可滑动、回到顶部按钮）。
- 原始页面的**颜色与加粗保留**（`<span style="color:…">`、`<b>`、`<mark>`），便于快速定位重点。
- 单文件自包含，没有任何外部依赖，离线也能看。

## 课程讲稿（音轨转写版，105 讲）

[ml-specialization/lectures/](https://3539755061.github.io/link-archive/ml-specialization/lectures/index.html) 收录吴恩达《机器学习专项课程》中文语音版（B 站 BV1DLRbBTE6E，105 个分 P，约 16.8 小时音轨）的转写讲稿。文本由本机语音识别生成并校正术语，按课程、周、讲编排，每段带时间戳，非官方字幕。未完成的讲在页面中显示为“转写中”，重跑生成脚本即可补全。

分讲索引：[`ml-specialization/lectures/README.md`](<ml-specialization/lectures/README.md>)；整篇合订本：[`ml-specialization/full.md`](ml-specialization/full.md)。

## 课程字幕重制版（画面硬字幕，105 讲全）

[ml-specialization/字幕重制版/](https://3539755061.github.io/link-archive/ml-specialization/%E5%AD%97%E5%B9%95%E9%87%8D%E5%88%B6%E7%89%88/index.html) 是另一套稿件：取同一课程 B 站 1080P 画面的底部黄色硬字幕，逐帧 OCR 后按句合并，再配画面稳定段的关键帧截图。与上面的音轨转写版同名讲次内容不同，互不替代。

- 105 讲、6407 个带时间戳的段落、1844 张关键帧，约 16.4 小时。
- 五种阅读风格：纸感、夜间、讲义、终端、双栏，选择记在浏览器本地。
- 每页顶部有翻页条与阅读进度，手机上吸顶常驻；时间戳排在正文右栏作旁注。
- 课程一、课程二与课程三（P105 访谈）均已出稿，逐讲画面核对后定稿。

## 吴恩达 2014 机器学习课程中文笔记（离线归档）

[ml2014-notes/](https://3539755061.github.io/link-archive/ml2014-notes/index.html) 收录 [www.ai-start.com/ml2014](http://www.ai-start.com/ml2014/) 的《斯坦福大学 2014 机器学习教程中文笔记》全十周页面：113 个小节、323 张配图，公式以 MathJax SVG 内嵌，离线可直接显示。抓取归档于 2026-12-07，图片与页面全部本地化，去掉了 Google 字体外链，周与周之间有翻页导航。

- 内容对应 2014 年单门课程（十一周、1.1–19.1），与上面 2022 年机器学习专项课程的两套稿件不是同一课程，互不替代。
- 入口页按周折叠列出全部小节，可直达具体小节；单页为原站排版，未改写文本。

## 课程字幕合集

[course-subtitles/](https://3539755061.github.io/link-archive/course-subtitles/index.html) 收录从夸克下载的 26 个课程资料包中提取的字幕：25 门课、2,423 讲、中文约 425 万字，每讲中英各一份 txt。站点每门课一页，中文正文为主、英文原文折叠展开，单页内目录吸顶。`course-subtitles/courses.json` 是课程索引，[index.html](https://3539755061.github.io/link-archive/course-subtitles/index.html) 为合集入口。

## 版权与免责

原文部分来自公开网络（期刊页、会议论文集、公众号文章等），**版权归原作者**，此处仅作研究与存档用途的摘录。归纳、评分与结论是本归档的整理意见，不构成对任何产品的评价或建议。课程讲稿与字幕的著作权同样归原课程作者。

## 更新方式

替换 `archive.html` / `archive.pdf` 或各课程目录后 `git commit && git push`，GitHub Pages 会在一分钟左右自动重新发布。仓库根目录的 `.nojekyll` 保证以中文命名的目录能直接访问。


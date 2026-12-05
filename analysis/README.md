# analysis/ — 风格分析层

文字存好了，还不够。她到底怎么说话的？主号一套、小号一套、演唱会上又一套。这层就是把这事量化了——句长、人称、隐喻、标点，全都算出来了。这层也没人做过！！

文件 | 内容
---|---
style_guide.md | 分语域文风指南：主号/小号/跨平台 caption/B站口语/演唱会 talking 五套语域怎么说话，全量化；v0.2 增称呼系统与情绪表达指纹
style_stats_v3.md | 风格统计 v3 的口径和数字（第一版内部池口径，保留）
style_stats_v4.md | **风格统计 v4（2026-12，35,386 新口径）**：六组重算+keyness 特征词+口头禅 n-gram+Burrows Delta 年度演化+时间线四曲线
personality_profile.md | **人格画像（2026-12 新增）**：十二维度，每维度一串带 corpus id 的原话证据+量化侧写
style_labels.jsonl | 26,062 条逐条风格标注（年代/句长档/人称/隐喻域/修辞动作/emoji/感叹号），按 id 和主池关联
evidence_pool_curated.jsonl | 1,679 条精选证据，全部是她本人公开发言，带原始链接
exemplars.md | 场景样例：舞台开场、日常、演唱会、吃货名场面（35 盘肉三段时间线）这些场景的高置信片段，每条带 corpus id

两个注意：

- style_guide 的统计基于内部全量语料（44,641 条，比公开池大）。开头引用的文件名是内部文件。读的时候以这层的 style_stats_v3.md 为准～
- style_labels 约 80% 能直接 join 主池；剩下的指向没发布的早期内部版本，只有标签、没有文本。exemplars 每条的 corpus id 都能回 ../data/ 查原文。引用控制长度～

# data/ — 主池

她说过的话，全在这了！！四个文件，从公开平台一手洗出来的，一条条都带出处。每个字段什么意思看 ../docs/fields.md，怎么洗的看 ../docs/stats.md。

文件 | 内容 | 条数
---|---|---
corpus_public_safe_all.jsonl | 主池全量：bilibili 30,370 / weibo 3,940 / douyin 342 / site_17b331（考古站）269 / wechat 268 / xhs 183 / concert 14 | 35,386
songs.json | 作品元数据：单曲/专辑/OST/翻唱，日期/词曲编曲署名/76 条她本人创作标记，置信度分级。不含歌词原文 | 277
weibo_public_safe.jsonl | 微博子集（主号+小号+回捞）。大号条目带 source_url 原微博链接；小号（alt 账号）链接在 provenance.url | 3,940
concert_talking.jsonl | 演唱会现场讲话（录音转写） | 14

用之前说四件事：

- 41 条 use_policy = generation_allowed_paraphrase_only（2018 艺考专访，粉丝剪辑、单来源）：引用请转述、别逐字长引。
- 微博小号条目 verified = false（single-source），用的时候自己交叉核实一下。
- 早期微博/考古站回捞的 1,932 条 use_policy 未标——按入池口径视同 public_safe_generation；多人直播（2021-02《嗨吃嗨唱营业中》）已整域剔除，池内不存在。
- 时间范围 2011-06-29 → 2026-11-29（字幕条目的 date 是视频上传日，不等于她说话的那天；场次日期以 ../refined/facts.json 为准）。按月翻、按视频翻，去 ../index/。

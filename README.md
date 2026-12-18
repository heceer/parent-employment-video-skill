# parent-employment-video-skill（高校家长向就业短视频 Skill 与 Prompt 仓库）

面向**中国大陆高校家长向就业规划短视频账号**（完整融汇 **56 条音画逐条拆解实证**：原账号 5 条深度诊断 ＋ 旧对标 16 条 ＋ 专业规划对标 18 条 ＋ 徐老师新 17 条 ＋ 长沙理工家长向 1–3 期交付实操）的独立 **Skill + 编导 Prompt + 实操沉淀库**。

> **垂类独立原则**：本仓库与机械/工科学生向仓库 `employment-video-skill` 完全拆分独立维护。家长向聚焦**「先扒热点再选题 + 全单爆独立拉新（严禁连续剧/严禁提下期）+ 家长大白话翻译（零专业黑话）+ 多校一鱼两吃（长沙理工/湖南科技等）+ 70% 宽痛点进公域 + 9:16 65%+ 真人出镜 + 结论前置大字正式简报贴片」**，拒绝套用学生向工作台或泛娱乐短剧逻辑。  
> **维护铁律**：本仓库仅存轻文本规则、Prompt、拆解库与版本日志（不传视频/音频/成片包大文件）。每次复盘或迭代后在本仓库 `commit + push + tag`，并同步本机 `C:\Users\13737\.agents\skills\parent-employment-video-skill\`。

## 仓库结构

```text
parent-employment-video-skill/
├── skills/parent-employment-video-skill/     # 可直接挂载到 Agent 的独立家长向 Skill
│   ├── SKILL.md                              # 核心总纲（9条红线、先扒热点、禁连续剧、大白话三刀法、视觉与核验）
│   ├── 今日热点.md                           # 实时滚动的高校家长向就业一手热点情报池（配合第0步定选题）
│   └── references/
│       ├── 01_anti-throttle-and-handoff.md   # 防限流红线、4类收口配比、亲子转发暗钩、置顶基座与4份MVP资料、私聊转接
│       ├── 02_openings-and-anti-fatigue.md   # 声画互补6大开场、F1-F4排期、6套骨架、五大锚点、大白话对照表与多校一鱼两吃
│       └── 03_formal-briefing-visuals.md     # 9:16 65%+纯真人留白、结论前置大字极简正式简报贴片、身份铭牌与合规盾牌
├── prompts/                                  # 6 套覆盖“扒热点定题 → 分职能写稿 → 置顶成交”全链路 Prompt
│   ├── 00_hotspot_research_and_topic_select.md # 第0步/双通道扒热点 + 3–4张候选卡讨论定题 + 多校一鱼两吃 SOP
│   ├── 01_major_gap_and_school_report.md     # F1/趋势与专业反差拆解（90–120s 独立拉新大白话版）
│   ├── 02_soe_threshold_and_decision_pk.md   # F1/央国企硬门槛排雷与路线对比（90–120s 独立拉新大白话版）
│   ├── 03_parent_voice_and_campus_truth.md   # F2&F3/家长嘴替、情绪托举与校园真相（零导流破圈口碑款）
│   ├── 04_timeline_checklist_and_template.md # F4/月度不冲突时间轴、避坑清单与可逐字照搬话术模板
│   └── 05_pinned_trust_story.md              # L3/主页置顶 2.5–3.5 分钟人设信任成交片（脱敏铁证承接转化）
├── playbooks/                                # 全量 56 条拆解与实战沉淀库
│   ├── legacy_21_video_diagnosis.md          # 旧 21 条全量诊断（原账号 5 条 6 大病根 + 旧对标 16 条 8 类模型 + 四大专业梯队）
│   ├── major_planning_18_video_patterns.md   # 专业拆解与升学规划 18 条对标精华（2026-12-14 批次）
│   ├── xu_17_video_teardown.md               # 徐老师讲大学生规划 17 条全量音画拆解（2026-12-17 批次）
│   ├── csust_3_episode_learnings.md          # 长沙理工家长向第 1–3 期交付复盘与 12 类专业资料映射红线
│   └── parent_comment_and_dm_sop.md          # 公开评论区 0 私信回复纪律 + 私聊四步承接与后端转交卡 SOP
└── CHANGELOG.md                              # 版本迭代日志
```

## 快速同步本地 Skill

```powershell
Copy-Item -Path ".\skills\parent-employment-video-skill\*" `
  -Destination "$env:USERPROFILE\.agents\skills\parent-employment-video-skill" `
  -Recurse -Force
```

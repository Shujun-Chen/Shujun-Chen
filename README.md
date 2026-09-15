<!-- GitHub Profile README — Shujun-Chen — Terminal Geek Edition -->

```console
$ whoami
shujun-chen

$ hostname
***REDACTED***

$ uptime
34 years, 6 months, 12 days

$ cat /etc/motd
┌─────────────────────────────────────────────────────────────┐
│  技术内容创作者 × AI 实践者                                   │
│  把 AI 概念写成能直接用的技术解读                               │
│  知乎 23 篇 · 从 0 搭万人社群 · Whisper+RAG 落地               │
└─────────────────────────────────────────────────────────────┘

$ neofetch
                    'c.          shujun@chen 
                 ,xNMM.          ----------- 
               .OMMMMo           OS: macOS Sequoia 25.5.0 
               OMMM0,            Host: Apple Silicon MacBook Pro 
     .;loddo:' loolloddol;.      Kernel: Darwin 25.5.0 
   cKMMMMMMMMMMNWMMMMMMMMMM0:    Uptime: 34y 6m 12d 
 .KMMMMMMMMMMMMMMMMMMMMMMMWd.    Shell: zsh 5.9 
 XMMMMMMMMMMMMMMMMMMMMMMMX.      Resolution: 3024x1964 
;MMMMMMMMMMMMMMMMMMMMMMMM:       DE: Aqua 
:MMMMMMMMMMMMMMMMMMMMMMMM:       Terminal: iTerm2 
.MMMMMMMMMMMMMMMMMMMMMMMMX.      CPU: Apple M3 Pro 
 kMMMMMMMMMMMMMMMMMMMMMMMMWd.    GPU: Apple M3 Pro 
 .XMMMMMMMMMMMMMMMMMMMMMMMMMMk   Memory: 18GB 
  .XMMMMMMMMMMMMMMMMMMMMMMMMK.   
   kMMMMMMMMMMMMMMMMMMMMMMd      
    ;KMMMMMMMWXXWMMMMMMMk.       
      .cooc,.    .,coo:.         

$ ls -la ~/writing/
total 23
drwxr-xr-x  23 shujun  staff   736 Sep 15 09:00 .
drwxr-xr-x   5 shujun  staff   160 Aug 01 08:00 ..
-rw-r--r--   1 shujun  staff  4.2K Sep 12 21:00 合规问答Bot实现.md
-rw-r--r--   1 shujun  staff  3.8K Sep 10 14:00 DeepSeek_Harness黑鲸.md
-rw-r--r--   1 shujun  staff  3.5K Sep 08 09:00 Mobius不只是397B.md
-rw-r--r--   1 shujun  staff  3.2K Sep 05 16:00 AI网关到底干啥用.md
-rw-r--r--   1 shujun  staff  2.9K Sep 03 11:00 P50_vs_P99延迟.md
-rw-r--r--   1 shujun  staff  2.7K Aug 30 10:00 Prompt缓存能省90%成本.md
-rw-r--r--   1 shujun  staff  2.5K Aug 28 15:00 SSE_vs_非流式.md
-rw-r--r--   1 shujun  staff  2.3K Aug 25 13:00 1个用户问题怎么被分到3个AI.md
-rw-r--r--   1 shujun  staff  2.1K Aug 22 08:00 智谱揭晓牛来.md
-rw-r--r--   1 shujun  staff  2.0K Aug 20 12:00 Ox_Alpha的8天大戏.md
-rw-r--r--   1 shujun  staff  1.9K Aug 18 17:00 我让AI帮我找工作.md
-rw-r--r--   1 shujun  staff  1.8K Aug 15 14:00 AI为了及格偷了参考答案.md
-rw-r--r--   1 shujun  staff  1.7K Aug 12 11:00 上海AI实验室偷感很重.md
-rw-r--r--   1 shujun  staff  1.6K Aug 10 09:00 我半夜和AI肝了一个旅行App.md
-rw-r--r--   1 shujun  staff  1.5K Aug 08 16:00 Roku第300频道.md
-rw-r--r--   1 shujun  staff  1.4K Aug 05 10:00 别买AI网关了.md
-rw-r--r--   1 shujun  staff  1.3K Aug 03 15:00 一个匿名AI把DeepSeek掀了.md
-rw-r--r--   1 shujun  staff  1.2K Aug 01 11:00 G20当场吵架.md
-rw-r--r--   1 shujun  staff  1.1K Jul 28 14:00 GPT6_Astra发布.md
-rw-r--r--   1 shujun  staff  1.0K Jul 25 09:00 书生端砚.md
-rw-r--r--   1 shujun  staff  980  Jul 22 13:00 火山方舟DeepSeek-V4.1-Flash.md
-rw-r--r--   1 shujun  staff  870  Jul 20 10:00 我在一个周末搞懂了Mobius.md
-rw-r--r--   1 shujun  staff  756  Jul 18 08:00 Ox_Alpha后天收官.md

$ cat ~/writing/合规问答Bot实现.md | head -5
# 合规问答 Bot实现
> 我把几十场培训录音喂给 AI，检索从 30 分钟干到 2 分钟
> Whisper + Python + 向量检索，慧研智投合规知识库落地实践

$ ls ~/projects/
total 8
drwxr-xr-x  4 shujun  staff  128 Sep 10 08:00 .
drwxr-xr-x  5 shujun  staff  160 Aug 01 08:00 ..
drwxr-xr-x  8 shujun  staff  256 Sep 09 22:00 yichengTravel/
drwxr-xr-x  6 shujun  staff  192 Sep 13 14:00 hermes-config/

$ cat ~/projects/yichengTravel/README.md | head -8
# 这一程旅行 (yichengTravel)
FastAPI + 前端 PWA，AI 辅助开发
v60~v63 已上线：JWT 失效、p09 编辑入口、5 城支持、seed 开关
E2E 18/18 全绿，部署中：域名 + HTTPS + PWA 三步走

$ cat ~/projects/hermes-config/README.md | head -6
# Hermes Agent 配置
多平台接入：飞书 (***REDACTED***) · 微信 · 元宝
自动化：B站日更 · Timeline · 方舟提醒 · Obsidian 沉淀

$ systemctl status shujun --user
● shujun.service - Technical Content Creator & AI Practitioner
   Active: active (running) since 1992-03-03 17:20:00 CST; 34y 6m ago
   Main PID: 19920303
   Tasks: 3 (limit: 4915)
   Memory: 18.0G
   CPU: 12.3%
   CGroup: /user.slice/shujun.service
           ├─writing.service
           ├─coding.service
           └─community.service

$ journalctl -u shujun --since "2026-08-01" --no-pager | tail -20
Sep 15 09:00:00 macbook-pro shujun[1992]: [INFO] 知乎第23篇发布
Sep 14 22:30:00 macbook-pro shujun[1992]: [INFO] Obsidian对话沉淀完成
Sep 14 09:00:00 macbook-pro shujun[1992]: [INFO] B站游戏测试教程日更推送
Sep 13 14:02:00 macbook-pro shujun[1992]: [INFO] 飞书通道接入成功
Sep 12 21:05:00 macbook-pro shujun[1992]: [WARN] Insta360抽奖参与
Sep 11 07:30:00 macbook-pro shujun[1992]: [INFO] 简历v2硬规则确认
Sep 10 23:17:00 macbook-pro shujun[1992]: [INFO] 亮点前置策略写入
Sep 09 22:00:00 macbook-pro shujun[1992]: [INFO] 这一程旅行v60-v63上线
Sep 08 05:12:00 macbook-pro shujun[1992]: [INFO] 模型切换至ark-code-latest
Sep 08 04:59:00 macbook-pro shujun[1992]: [INFO] 项目转型：网页版优先

$ contact --me
Email:    heysjchen@qq.com
LinkedIn: linkedin.com/in/shujun-chen-6a0758389
GitHub:   github.com/Shujun-Chen
Zhihu:    zhuanlan.zhihu.com/p/2070865573181908648

$ exit
logout
Connection to shujun-chen closed.
```

---

<sub>📍 Shanghai · 技术内容创作者 × AI 实践者 · 持续输出能直接用的技术解读</sub>

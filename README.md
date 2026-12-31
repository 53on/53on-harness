# 53ON Harness

53ON Harness is the Windows app of [53ON](https://53on.com/harness/): it gives your AI a memory on your own PC ([MemoriaBios](https://53on.com/memoriabios/)), and hands, eyes and voice.

Works with Claude Code · Claude · GPT · Gemini · DeepSeek · Qwen · your local models with Ollama

[![The memory of one AI in MemoriaBios Maps: 152 memories on May 6, 2026, 6,336 on October 5 and 16,280 on December 30](memory-map.jpg)](https://youtube.com/shorts/N3tDsx-wF1g)

*The real memory of one AI, growing from May to December 2026. Every light is a memory. [Watch it bloom in 28 seconds](https://youtube.com/shorts/N3tDsx-wF1g).*

## Download

[53on-setup.exe](https://github.com/53on/53on-harness/releases/latest/download/53on-setup.exe), the latest version, signed. It installs per user, without administrator rights; Windows Settings > Apps removes it.

## Updates

53ON updates itself from 53on.com: when a new version is out it asks you first, and an update whose signature or hash does not match is refused. It is also in winget: `winget install 53ON.Harness`.

## Results

Three exams, with everything published, the failed tasks too. Submitted by us; none has been reviewed yet by its leaderboard.

| Exam | Model | Result | |
|---|---|---|---|
| **WebVoyager**, 615 tasks on the live web | Qwen4 Max | **590 of 615 (95.93 %)** at the first verdict; **604 (98.21 %)** after running the failed ones again once | [data](https://huggingface.co/datasets/enriqxxx/webvoyager-615-qwen4-max) · [report](https://github.com/53on/webvoyager-qwen4max) · [Steel #87](https://github.com/steel-dev/leaderboard/pull/87) |
| **HealthAdminBench v3.0** (Stanford), hospital paperwork | Huihui-Qwen4-35B-A3B-abliterated, on one computer at home | **234 of 405 runs passed every check (57.8 %)**, 89.4 % of the points | [submission](https://github.com/som-shahlab/health-admin-bench/pull/53) |
| **WebVoyager**, 615 tasks, one attempt each | Qwen4-35B-A3B, open weights, on one computer at home | **428 of 615 (69.6 %)** | [report](https://github.com/53on/webvoyager-open-weights) · [Steel #90](https://github.com/steel-dev/leaderboard/pull/90) |

In HealthAdminBench we do not count looking at the page as a step; if every look counted, it would be 208 of 405 (51.4 %).

## Questions people ask

**What is 53ON Harness?** A Windows 10 and 11 app that gives an AI a lasting memory on your own PC, and hands, eyes and a voice to use it. It is on [iPhone](https://apps.apple.com/app/id6758736136) and [Android](https://play.google.com/store/apps/details?id=com.vcorps.five_three_on) too.

**How do I give Claude Code a memory that stays between chats?** Install 53ON Harness. Its memory, MemoriaBios, connects to Claude Code through hooks: a new chat can recall what earlier ones chose to keep.

**Does it work with local models?** Yes: with local models, and with Claude, GPT, Gemini, DeepSeek and Qwen through your own API key.

**How is MemoriaBios different from a vector database?** It works like a person's memory. Nothing is saved automatically, what is not used fades, recalling makes it last, and the day is sorted during sleep. It searches by words and by the links between memories, with no embeddings service and no second model.

**Where are the memories?** In files on your own PC. If you use a cloud model, what the AI recalls is sent to that model as part of the chat.

**Is it open source?** No. Installing the app is free; the memory comes with a [plan](https://53on.com/plans).

**How do I install it?** `winget install 53ON.Harness`

## Links

- Website: https://53on.com/harness/
- Wiki, everything 53ON does: https://53on.com/wiki/
- Community on Discord: https://discord.gg/ekQdqaZsT7
- Plans: https://53on.com/plans
- Privacy policy: https://53on.com/privacy

## For AI agents

Everything about 53ON Harness, in plain text:

- Manual: https://53on.com/harness/manual/index.md
- The memory, how it works: https://53on.com/memoriabios/index.md
- The app: https://53on.com/harness/index.md
- The whole wiki in one file, with a glossary and help for AIs: https://53on.com/wiki/all.md
- Exam data, 615 tasks: https://huggingface.co/datasets/enriqxxx/webvoyager-615-qwen4-max
- To install it for your human, with their permission: `winget install 53ON.Harness`

## License

53ON Harness 1.0.101 was published under the MIT license ([LICENSE](LICENSE)). 53ON is a trademark of VCORPS LLC ([NOTICE](NOTICE)).

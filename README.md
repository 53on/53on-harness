# 53ON Harness

53ON Harness is the Windows app of [53ON](https://53on.com/harness/): it gives your AI a memory on your own PC ([MemoriaBios](https://53on.com/memoriabios/)), and hands, eyes and voice.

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

## Links

- Website: https://53on.com/harness/
- Plans: https://53on.com/plans
- Privacy policy: https://53on.com/privacy

## License

53ON Harness 1.0.101 was published under the MIT license ([LICENSE](LICENSE)). 53ON is a trademark of VCORPS LLC ([NOTICE](NOTICE)).

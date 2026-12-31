# 53ON Harness

53ON Harness is the Windows app of [53ON](https://53on.com/harness/): it gives your AI a memory on your own PC ([MemoriaBios](https://53on.com/memoriabios/)), and hands, eyes and voice.

## Download

[53on-setup.exe](https://github.com/53on/53on-harness/releases/latest/download/53on-setup.exe), the latest version, signed. It installs per user, without administrator rights; Windows Settings > Apps removes it.

## Updates

53ON updates itself from 53on.com: when a new version is out it asks you first, and an update whose signature or hash does not match is refused. It is also in winget: `winget install 53ON.Harness`.

## Results

Qwen4 Max inside 53ON Harness, on the 615 real web tasks of WebVoyager (27 to 29 December 2026):

| | Passed | |
|---|---|---|
| First verdict | 590 of 615 | 95.93 % |
| After running the failed ones again, once each | 604 of 615 | 98.21 % |

Both numbers go together. Every answer, verdict and reason, the failed ones too, with links to the screenshots: [on Hugging Face](https://huggingface.co/datasets/enriqxxx/webvoyager-615-qwen4-max). How it was run and judged: [the report](https://github.com/53on/webvoyager-qwen4max). We submitted it to Steel's leaderboard, and it has not been reviewed yet.

## Links

- Website: https://53on.com/harness/
- Plans: https://53on.com/plans
- Privacy policy: https://53on.com/privacy

## License

53ON Harness 1.0.101 was published under the MIT license ([LICENSE](LICENSE)). 53ON is a trademark of VCORPS LLC ([NOTICE](NOTICE)).

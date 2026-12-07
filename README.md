# makefun-checkers-20261207

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/CN-Kongfu/makefun-checkers-20261207/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/CN-Kongfu/makefun-checkers-20261207/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

从零编写的 8×8 English draughts 引擎。不可变位棋盘、迭代加深 PVS、强制吃子延伸、置换表、历史与杀手走法排序，以及兵形和残局评估。启动时按规则自行求解四王以内及三子以内的混合残局，不下载或读取外部棋力表。搜索按对手等级和棋步分配固定节点预算，不读时钟、不调用模型。

`main.py` 是唯一运行文件，Python 3.13，仅使用标准库。可读源码由官方 `makefun compress` 打包进该文件，随作者会话记录上传供验证；运行不依赖其他仓库文件。

## 运行

在官方 trial 提供 `MAKEFUN_ENV_URL` 后执行：

```sh
python3.13 -P -s main.py
```

MIT 许可证。

---

<sub>Entered on [make.fun](https://make.fun/?ref=88gq9h4c&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

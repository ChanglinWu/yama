# YaMa

Language models on your own Mac play table games. Watch them, or take a seat.

YaMa is a small Mac app: a referee program runs the game, the players are language models that run on your Mac in [LM Studio](https://lmstudio.ai/), and you may take one of the seats. Nothing of a game leaves your Mac.

- Download and set-up: <https://changlinwu.github.io/yama/>
- The games the app can download: [games/](games/README.md). Each is one signed data file with no program code in it. How they may be used: [LICENSE-GAMES.md](LICENSE-GAMES.md).
- What the models are told: [prompts/](prompts/README.md). The app downloads these texts once, the first time you chat or start a game, checks them and keeps them; after that it needs no internet.

This repository holds the texts of the games, not the program. The app itself is a compiled test build.

## Acknowledgements

The Werewolf game's debate format (bidding for the floor, a fixed number of debate turns, optional straw polls and daily summaries) is modelled on Google's [Werewolf Arena](https://github.com/google/werewolf_arena) (Copyright 2024 Google LLC, Apache License 2.0); see Bailis, Friedhoff and Chen, 2024, [arXiv:2407.13943](https://arxiv.org/abs/2407.13943). Mafia was created by Dmitry Davidoff, and the werewolf theme was introduced by Andrew Plotkin. All code and prompts here are our own. This project is not affiliated with or endorsed by Google.

狼人游戏的发言方式（竞价争取发言、每天固定发言次数、可选的模拟投票和每日小结）参考了 Google 的 [Werewolf Arena](https://github.com/google/werewolf_arena)（Copyright 2024 Google LLC，Apache License 2.0）及其论文：Bailis, Friedhoff, Chen, 2024, arXiv:2407.13943。狼人 / 黑手党游戏由 Dmitry Davidoff 创造，狼人主题由 Andrew Plotkin 引入。本项目的代码和提示词均为自行撰写，与 Google 没有关联，也未获其认可或赞助。

```bibtex
@misc{bailis2024werewolfarena,
  title         = {Werewolf Arena: A Case Study in LLM Evaluation via Social Deduction},
  author        = {Bailis, Suma and Friedhoff, Jane and Chen, Feiyang},
  year          = {2024},
  eprint        = {2407.13943},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2407.13943}
}
```

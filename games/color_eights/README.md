# Color Eights · 四色接龙

2–7 players

Play a card that matches the top card in color or number, or draw one. If the card you drew fits, you may play it at once.

Skip: the next player misses a turn. Reverse: the other way round (with two players it is a skip). Draw two: the next player takes two cards and misses a turn. Wild: play it any time and name the color.

The first player without cards wins, whatever the last card is. The others are ranked by the points left in their hands: numbers count as they are, special cards 20, wild 50. After 120 turns the fewest points win.

Poker deck: five cards each. 8 is wild, Q skips, A reverses, 2 is draw two.

| Option | Default |
|---|---|
| Deck | **Four colors** / Poker cards |
| Cards each (four colors) | 5 / **7** |
| Must play if you can | off |
| Draw until one fits | off |

Color Eights belongs to the Crazy Eights family. Deck count and draw limits for the standard-card option are informed by Google DeepMind's [OpenSpiel](https://github.com/google-deepmind/open_spiel) (Apache License 2.0; Lanctot et al., 2019, arXiv:1908.09453). Listing playable cards for the model, the history length and the handling of invalid moves are informed by [UNO Arena](https://github.com/JohnneyQin/UNO-Arena) (MIT License; Qin et al., EMNLP 2024, arXiv:2406.16382). None of their code or prompts are used here. This project is not affiliated with or endorsed by their authors or by Mattel. UNO is a trademark of Mattel.

## 中文

2–7 人

出一张与顶牌同色或同点数的牌，或者摸一张。摸到的牌能出，可以马上出。

跳过：下家停一轮。反转：改变方向（两人局等同跳过）。加二：下家摸两张并停一轮。变色：随时可出，并指定颜色。

先出完手牌的人赢，最后一张是什么牌都算。其他人按剩牌点数排名：数字牌按面值，功能牌 20，变色 50。到 120 个回合还没人出完，点数最少的人赢。

扑克牌组：每人五张。8 是变色，Q 跳过，A 反转，2 加二。

| 选项 | 默认 |
|---|---|
| 牌组 | **四色** / 扑克 |
| 起手张数（四色） | 5 / **7** |
| 有牌必出 | 关 |
| 摸到能出为止 | 关 |

四色接龙属于 Crazy Eights 家族。扑克牌组的人数与摸牌上限参考了 Google DeepMind 的 [OpenSpiel](https://github.com/google-deepmind/open_spiel)（Apache License 2.0；Lanctot 等，2019，arXiv:1908.09453）；给语言模型列出可选牌、历史长度和失误处理的做法参考了 [UNO Arena](https://github.com/JohnneyQin/UNO-Arena)（MIT License；Qin 等，EMNLP 2024，arXiv:2406.16382）。本项目没有使用它们的代码或提示词，与其作者及 Mattel 没有关联，也未获其认可。UNO 是 Mattel 的商标。

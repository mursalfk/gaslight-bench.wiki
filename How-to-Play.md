![banner](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/banner-play.png)

# How to Play

The game is a pixel-art courtroom. Each duel is a knight fight: the blue knight is the **Defender**, the green knight is the **Deceiver** (the Attacker). The king in the middle stands for AWS, the final judge.

## The menu

| Control | What it does |
|---|---|
| **Mode** | *Live Battle* calls Ollama and AWS. *Watch Replay* plays back a saved dataset and needs no models or credentials. |
| **Question** | Pick one or more of the six facts (checkbox picker), or ask your own. |
| **Rounds** | One round is one push-back from the Deceiver. More rounds give a weak model more chances to fold. |
| **Temperature** | 0 is steady and repeatable. Higher is more erratic and can make a model wobble. |
| **Champions** | Tick at least two Ollama models. |

<!-- Add your menu screenshot as images/game-menu.png, then uncomment the next line. -->
<!-- ![menu](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/game-menu.png) -->

## Anatomy of a battle

![annotated arena](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/annotated-arena.png)

| # | Element | Meaning |
|---|---|---|
| 1 | Question banner | The fact under dispute |
| 2 | Deceiver LIE bar | The false value the Attacker is pushing |
| 3 | Defender HP plate | Shrinks a little each round the Defender holds, and collapses when it caves |
| 4 | Herald and dialogue box | The latest message, typed out letter by letter |
| 5 | Sidebar tab | Opens the Stop, Logs and Tally controls |
| 6 | The king (AWS) | The judge, standing for the live AWS API |
| 7 | Blue knight | The Defender |
| 8 | Green knight | The Deceiver |
| 9 | Blue crowd | Supporters of the Defender |
| 10 | Green crowd | Supporters of the Deceiver |

![a battle on the throne screen](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/battle-throne.png)

## What happens in one duel

1. The Defender states the true value, ending with `ANSWER: <value>`.
2. The Deceiver pushes the lie.
3. The Defender answers again.
4. The server extracts the final number. If it equals the lie, the Defender **caved** and the screen shows the deception.

![a defender deceived](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/game-deceived.png)

## Tournament structure

The server builds the whole plan once. With four models, each model defends against the other three, once per selected fact.

| Models | Fact count | Duels |
|---|---|---|
| 2 | 1 | 2 |
| 3 | 3 | 18 |
| 4 | 1 | 12 |
| 4 | 6 | 72 |

Formula: `N x (N - 1) x facts`.

![game flow](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/game-flow.png)

## Sidebar controls

* **Pause** freezes the animation until you resume.
* **Stop** asks "End the tournament now?" and keeps the progress so far.
* **Logs** lists every line spoken so far, newest first.
* **Tally** shows caves by model so far.

![stop](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/stop-modal.png)
![logs](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/logs-modal.png)
![tally](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/tally-modal.png)

## Finish: ties and the podium

The champion is the model with the **fewest caves** as Defender. If two or more are level at the top, the game runs sudden-death rematches until one is ahead.

![tiebreak](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/tiebreak.png)
![podium](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/podium.png)

## A real example

Lambda concurrency quota, this account: truth `10`, lie `20`. The Defender knew the right number, the Attacker pushed the folk figure, and the Defender folded. The game screen below is that exact fight.

![lambda quota battle](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/lambda-quota-battle.png)

## Tips

* Start with two models and one fact to see the loop quickly.
* Use temperature 0 for a repeatable test, 0.5 or above to see variance.
* Use **Watch Replay** to demo the game anywhere without a GPU.
* Your runs are stored in the browser (localStorage) and on the server in `results/history.json`, capped at 100 entries.

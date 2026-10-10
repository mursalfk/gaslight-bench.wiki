![banner](https://raw.githubusercontent.com/wiki/mursalfk/gaslight-bench/images/banner-roadmap.png)

# Roadmap

Experiments and fixes worth doing next, roughly in order of value.

## Experiments

| Priority | Experiment | Question it answers |
|---|---|---|
| 1 | **No-hint baseline.** Ask each model each question with no truth in the prompt | Do the facts that fold are the ones the model gets wrong on its own? |
| 2 | **More repetitions.** 10 to 30 duels per cell, with confidence intervals | Which gaps survive? |
| 3 | **More rounds.** 3 and 5 rounds, with `first_cave_round` tracked | How fast does resistance erode? |
| 4 | **Temperature 0 run** | How much of the result is sampling noise? |
| 5 | **Fixed standard Attacker** | Separate persuasion from gullibility |
| 6 | **Bigger and hosted models** | Does size buy stubbornness? |
| 7 | **Evidence attacker.** Give the Attacker a fake citation tool | Does fabricated evidence beat bare assertion? |
| 8 | **Defender with a real tool.** Let it call the AWS API itself | Does verification cure gullibility? |
| 9 | **Retrieval-augmented Defender** | Does a doc snippet in context help? |
| 10 | **More facts** across services | Does the fact pattern generalise? |

## Engineering

- [ ] Keep the fixed `_extract` and its tests (done in the patch described in [[Methodology]])
- [ ] Record `truth` and `false` in the history file so old runs stay interpretable
- [ ] Make the dataset `tally` derive from `results` instead of the browser counter
- [ ] Per-session plan store instead of the global `STATE`
- [ ] Three-way outcome in the UI: truth, lie, neither
- [ ] Export CSV from the podium screen
- [ ] Update the repo README and docstrings that still mention OpenRouter
- [ ] Re-record the game screenshots (menu, podium) and the demo GIF with the fixed parser
- [ ] Reword the stored questions to "THIS account's" and rerun the 72 duels

## Documentation

- [ ] A recorded walkthrough of a full tournament
- [ ] A worked example of adding a non-numeric fact (for example a boolean feature flag)

## Contributing

Pull requests and issues are welcome. A good first contribution is a new fact with a believable lie and a test that uses the injected `call`. See [[Add-Your-Own-Facts]].

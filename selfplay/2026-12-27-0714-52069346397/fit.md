# Learned evaluation fit

417631 positions from 27307 games · train 333481, holdout 84150 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.648 | 71.9 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21803 | 0.637 | 65.0 % |
| turns 5-8 | 21282 | 0.584 | 69.4 % |
| turns 9-12 | 19387 | 0.517 | 74.7 % |
| turns 13+ | 21678 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.259 |
| runnerPoints | -0.203 |
| runnerPointsToWin | +0.203 |
| deck:core-weyland | +0.198 |
| pointsToWin | -0.194 |
| points | +0.194 |
| threatGain | +0.174 |
| remoteProgress | +0.134 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.112 |
| hqIce | +0.111 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.087 |
| runnerCoverage | -0.086 |
| deck | +0.085 |
| runnerRig | -0.084 |
| remoteIce | +0.070 |
| oddsRD | -0.069 |
| creditLead | +0.069 |
| agendaPointsInHand | -0.068 |
| deck:core-shaper | +0.064 |
| archivesAgendas | -0.061 |
| deck:core-hb | +0.060 |
| runnerBreakers | -0.059 |
| threatLoss | -0.055 |
| runnerCredits | -0.054 |
| remotes | -0.050 |
| remoteUnrezzed | +0.042 |
| hqUnrezzed | +0.040 |
| runnerTags | +0.038 |
| credits | +0.038 |
| rezDebt | +0.033 |
| unfunded | -0.032 |
| rdIce | +0.029 |
| hand | +0.027 |
| deck:core-criminal | +0.024 |
| oddsHQ | -0.021 |
| oddsRemote | +0.018 |
| turn | -0.014 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.002 |
| economyAssets | -0.002 |
| deck:core-jinteki | -0.002 |
| badPub | +0.000 |

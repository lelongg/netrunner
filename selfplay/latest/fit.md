# Learned evaluation fit

418047 positions from 27357 games · train 333703, holdout 84344 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.8 % |
| turns 5-8 | 21320 | 0.584 | 69.3 % |
| turns 9-12 | 19413 | 0.516 | 74.7 % |
| turns 13+ | 21768 | 0.452 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.194 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.176 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.111 |
| rdDensity | -0.109 |
| agendasInHand | -0.092 |
| deck:core-anarch | -0.090 |
| runnerRig | -0.089 |
| runnerCoverage | -0.086 |
| deck | +0.084 |
| remoteIce | +0.069 |
| agendaPointsInHand | -0.068 |
| creditLead | +0.068 |
| oddsRD | -0.068 |
| deck:core-hb | +0.065 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.061 |
| deck:core-shaper | +0.061 |
| threatLoss | -0.059 |
| runnerCredits | -0.055 |
| hqUnrezzed | +0.048 |
| remotes | -0.046 |
| remoteUnrezzed | +0.041 |
| runnerTags | +0.038 |
| rezDebt | +0.038 |
| credits | +0.037 |
| unfunded | -0.035 |
| hand | +0.031 |
| deck:core-criminal | +0.028 |
| rdIce | +0.027 |
| oddsRemote | +0.016 |
| oddsHQ | -0.015 |
| turn | -0.009 |
| deck:core-jinteki | -0.006 |
| runnerHand | +0.003 |
| economyAssets | -0.003 |
| rdUnrezzed | -0.000 |
| badPub | +0.000 |

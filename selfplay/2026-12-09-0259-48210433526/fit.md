# Learned evaluation fit

418654 positions from 27357 games · train 334387, holdout 84267 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.5 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.638 | 64.8 % |
| turns 5-8 | 21323 | 0.585 | 69.3 % |
| turns 9-12 | 19427 | 0.518 | 74.6 % |
| turns 13+ | 21674 | 0.452 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.253 |
| runnerPoints | -0.201 |
| runnerPointsToWin | +0.201 |
| deck:core-weyland | +0.194 |
| pointsToWin | -0.193 |
| points | +0.193 |
| threatGain | +0.177 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.115 |
| hqIce | +0.113 |
| runnerRig | -0.091 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.087 |
| deck | +0.084 |
| runnerCoverage | -0.081 |
| remoteIce | +0.070 |
| creditLead | +0.069 |
| agendaPointsInHand | -0.069 |
| oddsRD | -0.068 |
| deck:core-shaper | +0.062 |
| archivesAgendas | -0.062 |
| deck:core-hb | +0.060 |
| runnerBreakers | -0.059 |
| threatLoss | -0.055 |
| remotes | -0.054 |
| runnerCredits | -0.053 |
| hqUnrezzed | +0.045 |
| credits | +0.040 |
| runnerTags | +0.040 |
| remoteUnrezzed | +0.039 |
| unfunded | -0.033 |
| rezDebt | +0.033 |
| hand | +0.029 |
| deck:core-criminal | +0.024 |
| rdIce | +0.023 |
| oddsHQ | -0.018 |
| oddsRemote | +0.015 |
| turn | -0.012 |
| runnerHand | +0.006 |
| deck:core-jinteki | -0.006 |
| rdUnrezzed | +0.003 |
| economyAssets | -0.002 |
| badPub | +0.000 |

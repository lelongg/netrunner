# Learned evaluation fit

418100 positions from 27357 games · train 333820, holdout 84280 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.648 | 72.2 % | 64.8 % |
| holdout | 0.548 | 0.647 | 71.8 % | 65.1 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.638 | 64.8 % |
| turns 5-8 | 21293 | 0.585 | 69.3 % |
| turns 9-12 | 19400 | 0.516 | 74.6 % |
| turns 13+ | 21745 | 0.449 | 78.9 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.253 |
| runnerPoints | -0.201 |
| runnerPointsToWin | +0.201 |
| deck:core-weyland | +0.197 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.174 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.114 |
| hqIce | +0.111 |
| deck:core-anarch | -0.090 |
| agendasInHand | -0.089 |
| runnerCoverage | -0.088 |
| deck | +0.085 |
| runnerRig | -0.082 |
| agendaPointsInHand | -0.072 |
| oddsRD | -0.071 |
| remoteIce | +0.070 |
| creditLead | +0.069 |
| runnerBreakers | -0.063 |
| archivesAgendas | -0.063 |
| deck:core-shaper | +0.062 |
| threatLoss | -0.058 |
| deck:core-hb | +0.058 |
| runnerCredits | -0.055 |
| remotes | -0.051 |
| remoteUnrezzed | +0.043 |
| hqUnrezzed | +0.041 |
| runnerTags | +0.040 |
| rezDebt | +0.039 |
| credits | +0.038 |
| unfunded | -0.031 |
| hand | +0.029 |
| deck:core-criminal | +0.027 |
| rdIce | +0.024 |
| oddsRemote | +0.020 |
| oddsHQ | -0.018 |
| turn | -0.008 |
| deck:core-jinteki | -0.007 |
| runnerHand | +0.004 |
| economyAssets | -0.001 |
| rdUnrezzed | +0.000 |
| badPub | +0.000 |

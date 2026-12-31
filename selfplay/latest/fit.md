# Learned evaluation fit

418233 positions from 27357 games · train 334041, holdout 84192 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.648 | 71.7 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21834 | 0.638 | 64.9 % |
| turns 5-8 | 21291 | 0.585 | 69.3 % |
| turns 9-12 | 19365 | 0.518 | 74.4 % |
| turns 13+ | 21702 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.426 |
| deck:core-nbn | -0.255 |
| runnerPointsToWin | +0.203 |
| runnerPoints | -0.203 |
| deck:core-weyland | +0.197 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.112 |
| deck:core-anarch | -0.090 |
| runnerCoverage | -0.089 |
| agendasInHand | -0.088 |
| deck | +0.085 |
| runnerRig | -0.079 |
| remoteIce | +0.073 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.068 |
| oddsRD | -0.066 |
| archivesAgendas | -0.065 |
| deck:core-shaper | +0.063 |
| runnerBreakers | -0.060 |
| threatLoss | -0.060 |
| deck:core-hb | +0.058 |
| runnerCredits | -0.054 |
| remotes | -0.049 |
| hqUnrezzed | +0.045 |
| runnerTags | +0.040 |
| remoteUnrezzed | +0.040 |
| credits | +0.038 |
| unfunded | -0.036 |
| rezDebt | +0.034 |
| hand | +0.028 |
| rdIce | +0.028 |
| deck:core-criminal | +0.027 |
| oddsRemote | +0.019 |
| oddsHQ | -0.018 |
| turn | -0.014 |
| deck:core-jinteki | -0.005 |
| rdUnrezzed | -0.003 |
| runnerHand | +0.003 |
| economyAssets | -0.002 |
| badPub | +0.000 |

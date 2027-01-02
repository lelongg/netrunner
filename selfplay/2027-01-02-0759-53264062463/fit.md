# Learned evaluation fit

418302 positions from 27357 games · train 334161, holdout 84141 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.8 % |
| holdout | 0.550 | 0.649 | 71.6 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.640 | 64.5 % |
| turns 5-8 | 21314 | 0.586 | 69.2 % |
| turns 9-12 | 19391 | 0.518 | 74.4 % |
| turns 13+ | 21594 | 0.452 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.253 |
| runnerPointsToWin | +0.202 |
| runnerPoints | -0.202 |
| deck:core-weyland | +0.197 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.112 |
| hqIce | +0.108 |
| agendasInHand | -0.089 |
| runnerRig | -0.087 |
| deck:core-anarch | -0.086 |
| runnerCoverage | -0.083 |
| deck | +0.082 |
| creditLead | +0.070 |
| remoteIce | +0.070 |
| agendaPointsInHand | -0.070 |
| oddsRD | -0.066 |
| archivesAgendas | -0.063 |
| deck:core-hb | +0.060 |
| runnerBreakers | -0.059 |
| deck:core-shaper | +0.059 |
| threatLoss | -0.058 |
| runnerCredits | -0.054 |
| remotes | -0.053 |
| hqUnrezzed | +0.043 |
| runnerTags | +0.041 |
| credits | +0.040 |
| remoteUnrezzed | +0.039 |
| rezDebt | +0.036 |
| hand | +0.030 |
| unfunded | -0.029 |
| rdIce | +0.027 |
| deck:core-criminal | +0.027 |
| oddsHQ | -0.019 |
| oddsRemote | +0.018 |
| turn | -0.009 |
| deck:core-jinteki | -0.008 |
| economyAssets | -0.008 |
| rdUnrezzed | -0.003 |
| runnerHand | +0.002 |
| badPub | +0.000 |

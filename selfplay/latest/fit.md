# Learned evaluation fit

417911 positions from 27357 games · train 333971, holdout 83940 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.547 | 0.648 | 71.9 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.638 | 64.8 % |
| turns 5-8 | 21281 | 0.585 | 69.4 % |
| turns 9-12 | 19351 | 0.514 | 74.9 % |
| turns 13+ | 21467 | 0.447 | 78.9 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.255 |
| runnerPoints | -0.200 |
| runnerPointsToWin | +0.200 |
| points | +0.193 |
| pointsToWin | -0.193 |
| deck:core-weyland | +0.191 |
| threatGain | +0.175 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.115 |
| rdDensity | -0.111 |
| runnerRig | -0.089 |
| agendasInHand | -0.089 |
| deck:core-anarch | -0.089 |
| deck | +0.086 |
| runnerCoverage | -0.085 |
| remoteIce | +0.073 |
| oddsRD | -0.070 |
| agendaPointsInHand | -0.068 |
| creditLead | +0.067 |
| deck:core-hb | +0.066 |
| deck:core-shaper | +0.062 |
| archivesAgendas | -0.062 |
| runnerBreakers | -0.060 |
| threatLoss | -0.055 |
| runnerCredits | -0.054 |
| remotes | -0.053 |
| hqUnrezzed | +0.048 |
| remoteUnrezzed | +0.041 |
| runnerTags | +0.039 |
| rezDebt | +0.037 |
| credits | +0.036 |
| unfunded | -0.031 |
| hand | +0.029 |
| deck:core-criminal | +0.026 |
| rdIce | +0.024 |
| oddsHQ | -0.017 |
| oddsRemote | +0.017 |
| turn | -0.012 |
| deck:core-jinteki | -0.006 |
| economyAssets | -0.006 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

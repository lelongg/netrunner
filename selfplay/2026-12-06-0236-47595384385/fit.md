# Learned evaluation fit

418132 positions from 27357 games · train 334035, holdout 84097 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.647 | 71.8 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.8 % |
| turns 5-8 | 21319 | 0.585 | 69.3 % |
| turns 9-12 | 19389 | 0.517 | 74.6 % |
| turns 13+ | 21546 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.254 |
| runnerPoints | -0.204 |
| runnerPointsToWin | +0.204 |
| deck:core-weyland | +0.193 |
| points | +0.192 |
| pointsToWin | -0.192 |
| threatGain | +0.173 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.128 |
| hqIce | +0.115 |
| rdDensity | -0.111 |
| agendasInHand | -0.088 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.088 |
| runnerRig | -0.083 |
| deck | +0.081 |
| creditLead | +0.070 |
| agendaPointsInHand | -0.070 |
| remoteIce | +0.069 |
| oddsRD | -0.068 |
| deck:core-hb | +0.067 |
| runnerBreakers | -0.063 |
| deck:core-shaper | +0.061 |
| archivesAgendas | -0.061 |
| threatLoss | -0.056 |
| runnerCredits | -0.054 |
| remotes | -0.050 |
| hqUnrezzed | +0.041 |
| credits | +0.040 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.038 |
| rezDebt | +0.038 |
| unfunded | -0.032 |
| hand | +0.027 |
| rdIce | +0.027 |
| deck:core-criminal | +0.026 |
| oddsRemote | +0.018 |
| oddsHQ | -0.016 |
| deck:core-jinteki | -0.010 |
| turn | -0.008 |
| runnerHand | +0.006 |
| economyAssets | -0.006 |
| rdUnrezzed | -0.002 |
| badPub | +0.000 |

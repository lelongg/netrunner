# Learned evaluation fit

418424 positions from 27357 games · train 334082, holdout 84342 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.649 | 71.8 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.9 % |
| turns 5-8 | 21320 | 0.585 | 69.3 % |
| turns 9-12 | 19408 | 0.515 | 74.6 % |
| turns 13+ | 21771 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.199 |
| pointsToWin | -0.195 |
| points | +0.195 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.086 |
| runnerRig | -0.086 |
| deck | +0.085 |
| runnerCoverage | -0.083 |
| oddsRD | -0.071 |
| remoteIce | +0.071 |
| creditLead | +0.070 |
| archivesAgendas | -0.068 |
| agendaPointsInHand | -0.068 |
| deck:core-hb | +0.061 |
| deck:core-shaper | +0.060 |
| threatLoss | -0.059 |
| runnerBreakers | -0.058 |
| runnerCredits | -0.055 |
| remotes | -0.053 |
| hqUnrezzed | +0.044 |
| remoteUnrezzed | +0.040 |
| credits | +0.040 |
| runnerTags | +0.038 |
| rezDebt | +0.036 |
| unfunded | -0.032 |
| deck:core-criminal | +0.028 |
| hand | +0.026 |
| rdIce | +0.022 |
| oddsRemote | +0.021 |
| oddsHQ | -0.017 |
| turn | -0.011 |
| deck:core-jinteki | -0.007 |
| runnerHand | +0.006 |
| economyAssets | -0.003 |
| rdUnrezzed | +0.000 |
| badPub | +0.000 |

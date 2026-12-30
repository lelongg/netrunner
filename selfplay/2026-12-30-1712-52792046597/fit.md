# Learned evaluation fit

418427 positions from 27357 games · train 334247, holdout 84180 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.540 | 0.649 | 72.3 % | 64.8 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.638 | 64.9 % |
| turns 5-8 | 21307 | 0.585 | 69.2 % |
| turns 9-12 | 19397 | 0.517 | 74.6 % |
| turns 13+ | 21633 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.259 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.200 |
| pointsToWin | -0.194 |
| points | +0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.109 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.088 |
| runnerRig | -0.087 |
| runnerCoverage | -0.084 |
| deck | +0.082 |
| remoteIce | +0.071 |
| creditLead | +0.070 |
| oddsRD | -0.069 |
| agendaPointsInHand | -0.068 |
| archivesAgendas | -0.062 |
| deck:core-shaper | +0.062 |
| deck:core-hb | +0.062 |
| runnerBreakers | -0.059 |
| runnerCredits | -0.056 |
| threatLoss | -0.056 |
| remotes | -0.053 |
| hqUnrezzed | +0.044 |
| remoteUnrezzed | +0.043 |
| runnerTags | +0.041 |
| unfunded | -0.038 |
| credits | +0.038 |
| rezDebt | +0.034 |
| hand | +0.028 |
| deck:core-criminal | +0.026 |
| rdIce | +0.024 |
| oddsHQ | -0.018 |
| oddsRemote | +0.018 |
| turn | -0.013 |
| deck:core-jinteki | -0.007 |
| runnerHand | +0.006 |
| economyAssets | -0.002 |
| rdUnrezzed | -0.000 |
| badPub | +0.000 |

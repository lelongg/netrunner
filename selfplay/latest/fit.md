# Learned evaluation fit

418360 positions from 27357 games · train 334225, holdout 84135 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.649 | 71.8 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21840 | 0.639 | 64.8 % |
| turns 5-8 | 21303 | 0.585 | 69.3 % |
| turns 9-12 | 19370 | 0.516 | 74.7 % |
| turns 13+ | 21622 | 0.449 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.259 |
| runnerPointsToWin | +0.200 |
| runnerPoints | -0.200 |
| deck:core-weyland | +0.198 |
| points | +0.192 |
| pointsToWin | -0.192 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.131 |
| hqIce | +0.117 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.091 |
| runnerCoverage | -0.088 |
| agendasInHand | -0.086 |
| runnerRig | -0.086 |
| deck | +0.084 |
| creditLead | +0.070 |
| remoteIce | +0.070 |
| agendaPointsInHand | -0.068 |
| oddsRD | -0.067 |
| deck:core-shaper | +0.063 |
| deck:core-hb | +0.063 |
| archivesAgendas | -0.061 |
| runnerBreakers | -0.061 |
| threatLoss | -0.056 |
| runnerCredits | -0.053 |
| remotes | -0.051 |
| hqUnrezzed | +0.042 |
| credits | +0.040 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.038 |
| rezDebt | +0.035 |
| unfunded | -0.034 |
| hand | +0.032 |
| deck:core-criminal | +0.027 |
| rdIce | +0.020 |
| oddsRemote | +0.019 |
| oddsHQ | -0.019 |
| turn | -0.010 |
| deck:core-jinteki | -0.006 |
| runnerHand | +0.003 |
| economyAssets | -0.003 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

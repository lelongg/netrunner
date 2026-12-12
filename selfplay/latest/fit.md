# Learned evaluation fit

418402 positions from 27357 games · train 334271, holdout 84131 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.549 | 0.650 | 71.7 % | 64.6 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.640 | 64.6 % |
| turns 5-8 | 21311 | 0.585 | 69.3 % |
| turns 9-12 | 19399 | 0.517 | 74.5 % |
| turns 13+ | 21578 | 0.450 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.252 |
| runnerPointsToWin | +0.203 |
| runnerPoints | -0.203 |
| points | +0.193 |
| pointsToWin | -0.193 |
| deck:core-weyland | +0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.113 |
| rdDensity | -0.110 |
| deck:core-anarch | -0.091 |
| agendasInHand | -0.090 |
| runnerCoverage | -0.087 |
| runnerRig | -0.084 |
| deck | +0.084 |
| oddsRD | -0.072 |
| remoteIce | +0.070 |
| creditLead | +0.069 |
| agendaPointsInHand | -0.068 |
| deck:core-shaper | +0.065 |
| archivesAgendas | -0.063 |
| runnerBreakers | -0.062 |
| deck:core-hb | +0.060 |
| threatLoss | -0.057 |
| runnerCredits | -0.054 |
| remotes | -0.051 |
| hqUnrezzed | +0.044 |
| remoteUnrezzed | +0.042 |
| runnerTags | +0.039 |
| credits | +0.039 |
| unfunded | -0.035 |
| rezDebt | +0.034 |
| hand | +0.030 |
| rdIce | +0.028 |
| deck:core-criminal | +0.025 |
| oddsRemote | +0.018 |
| oddsHQ | -0.016 |
| turn | -0.010 |
| economyAssets | -0.006 |
| deck:core-jinteki | -0.006 |
| rdUnrezzed | -0.005 |
| runnerHand | +0.003 |
| badPub | +0.000 |

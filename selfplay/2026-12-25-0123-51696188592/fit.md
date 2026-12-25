# Learned evaluation fit

418314 positions from 27357 games · train 334210, holdout 84104 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.550 | 0.650 | 71.7 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.640 | 64.7 % |
| turns 5-8 | 21294 | 0.585 | 69.3 % |
| turns 9-12 | 19349 | 0.517 | 74.6 % |
| turns 13+ | 21619 | 0.454 | 78.4 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.200 |
| runnerPointsToWin | +0.200 |
| pointsToWin | -0.193 |
| points | +0.193 |
| deck:core-weyland | +0.192 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.131 |
| hqIce | +0.113 |
| rdDensity | -0.111 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.089 |
| runnerRig | -0.088 |
| runnerCoverage | -0.086 |
| deck | +0.084 |
| remoteIce | +0.069 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.068 |
| oddsRD | -0.067 |
| deck:core-hb | +0.066 |
| runnerBreakers | -0.063 |
| deck:core-shaper | +0.061 |
| threatLoss | -0.061 |
| archivesAgendas | -0.059 |
| runnerCredits | -0.053 |
| remotes | -0.053 |
| hqUnrezzed | +0.047 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.039 |
| credits | +0.038 |
| rezDebt | +0.037 |
| unfunded | -0.032 |
| hand | +0.030 |
| rdIce | +0.027 |
| deck:core-criminal | +0.026 |
| oddsRemote | +0.020 |
| oddsHQ | -0.016 |
| turn | -0.009 |
| economyAssets | -0.006 |
| deck:core-jinteki | -0.005 |
| rdUnrezzed | +0.002 |
| runnerHand | +0.002 |
| badPub | +0.000 |

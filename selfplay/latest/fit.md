# Learned evaluation fit

418259 positions from 27357 games · train 334078, holdout 84181 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.548 | 0.648 | 71.8 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.638 | 64.9 % |
| turns 5-8 | 21316 | 0.585 | 69.3 % |
| turns 9-12 | 19411 | 0.516 | 74.6 % |
| turns 13+ | 21612 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.204 |
| runnerPointsToWin | +0.204 |
| pointsToWin | -0.192 |
| points | +0.192 |
| deck:core-weyland | +0.192 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.114 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.090 |
| agendasInHand | -0.089 |
| runnerCoverage | -0.084 |
| deck | +0.082 |
| runnerRig | -0.081 |
| agendaPointsInHand | -0.072 |
| oddsRD | -0.068 |
| creditLead | +0.067 |
| remoteIce | +0.067 |
| deck:core-hb | +0.066 |
| deck:core-shaper | +0.065 |
| archivesAgendas | -0.060 |
| threatLoss | -0.059 |
| runnerBreakers | -0.056 |
| remotes | -0.055 |
| runnerCredits | -0.053 |
| hqUnrezzed | +0.044 |
| remoteUnrezzed | +0.043 |
| runnerTags | +0.041 |
| credits | +0.038 |
| unfunded | -0.035 |
| rezDebt | +0.032 |
| hand | +0.030 |
| rdIce | +0.027 |
| deck:core-criminal | +0.025 |
| oddsRemote | +0.020 |
| oddsHQ | -0.018 |
| turn | -0.011 |
| deck:core-jinteki | -0.007 |
| runnerHand | +0.005 |
| economyAssets | -0.004 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

# Learned evaluation fit

417987 positions from 27357 games · train 333660, holdout 84327 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.548 | 0.647 | 71.8 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.637 | 65.1 % |
| turns 5-8 | 21315 | 0.585 | 69.4 % |
| turns 9-12 | 19425 | 0.518 | 74.6 % |
| turns 13+ | 21745 | 0.452 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.255 |
| runnerPointsToWin | +0.198 |
| runnerPoints | -0.198 |
| deck:core-weyland | +0.198 |
| points | +0.192 |
| pointsToWin | -0.192 |
| threatGain | +0.174 |
| remoteProgress | +0.134 |
| remoteAgendaPoints | +0.129 |
| rdDensity | -0.116 |
| hqIce | +0.110 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.090 |
| runnerCoverage | -0.088 |
| deck | +0.085 |
| runnerRig | -0.084 |
| agendaPointsInHand | -0.071 |
| creditLead | +0.071 |
| deck:core-shaper | +0.068 |
| remoteIce | +0.067 |
| oddsRD | -0.067 |
| archivesAgendas | -0.063 |
| runnerBreakers | -0.062 |
| deck:core-hb | +0.058 |
| threatLoss | -0.056 |
| runnerCredits | -0.054 |
| remotes | -0.049 |
| hqUnrezzed | +0.045 |
| remoteUnrezzed | +0.041 |
| credits | +0.041 |
| runnerTags | +0.039 |
| rezDebt | +0.039 |
| unfunded | -0.032 |
| hand | +0.029 |
| rdIce | +0.025 |
| deck:core-criminal | +0.023 |
| oddsHQ | -0.017 |
| oddsRemote | +0.017 |
| turn | -0.010 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.004 |
| economyAssets | -0.001 |
| badPub | +0.000 |

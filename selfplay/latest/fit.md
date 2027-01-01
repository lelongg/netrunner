# Learned evaluation fit

418279 positions from 27357 games · train 334269, holdout 84010 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.647 | 71.8 % | 65.1 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21836 | 0.638 | 64.9 % |
| turns 5-8 | 21296 | 0.583 | 69.5 % |
| turns 9-12 | 19360 | 0.516 | 74.6 % |
| turns 13+ | 21518 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.425 |
| deck:core-nbn | -0.256 |
| runnerPointsToWin | +0.202 |
| runnerPoints | -0.202 |
| deck:core-weyland | +0.196 |
| points | +0.192 |
| pointsToWin | -0.192 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.131 |
| rdDensity | -0.114 |
| hqIce | +0.112 |
| agendasInHand | -0.089 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.087 |
| deck | +0.084 |
| runnerRig | -0.078 |
| oddsRD | -0.072 |
| remoteIce | +0.069 |
| agendaPointsInHand | -0.068 |
| creditLead | +0.068 |
| archivesAgendas | -0.065 |
| deck:core-hb | +0.063 |
| runnerBreakers | -0.062 |
| deck:core-shaper | +0.059 |
| threatLoss | -0.056 |
| runnerCredits | -0.050 |
| remotes | -0.048 |
| hqUnrezzed | +0.041 |
| remoteUnrezzed | +0.041 |
| credits | +0.040 |
| runnerTags | +0.039 |
| unfunded | -0.035 |
| rezDebt | +0.035 |
| hand | +0.031 |
| deck:core-criminal | +0.028 |
| rdIce | +0.023 |
| oddsHQ | -0.019 |
| oddsRemote | +0.018 |
| turn | -0.010 |
| deck:core-jinteki | -0.007 |
| runnerHand | +0.005 |
| rdUnrezzed | -0.004 |
| economyAssets | -0.003 |
| badPub | +0.000 |

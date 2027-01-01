# Learned evaluation fit

418276 positions from 27357 games · train 334186, holdout 84090 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.550 | 0.650 | 71.6 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.640 | 64.6 % |
| turns 5-8 | 21283 | 0.587 | 69.2 % |
| turns 9-12 | 19343 | 0.519 | 74.4 % |
| turns 13+ | 21622 | 0.452 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.252 |
| runnerPointsToWin | +0.202 |
| runnerPoints | -0.202 |
| deck:core-weyland | +0.193 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.113 |
| rdDensity | -0.112 |
| deck:core-anarch | -0.091 |
| agendasInHand | -0.089 |
| runnerCoverage | -0.087 |
| deck | +0.086 |
| runnerRig | -0.085 |
| agendaPointsInHand | -0.070 |
| remoteIce | +0.069 |
| oddsRD | -0.069 |
| creditLead | +0.068 |
| archivesAgendas | -0.065 |
| deck:core-shaper | +0.064 |
| deck:core-hb | +0.063 |
| runnerBreakers | -0.061 |
| threatLoss | -0.055 |
| remotes | -0.052 |
| runnerCredits | -0.051 |
| hqUnrezzed | +0.046 |
| credits | +0.039 |
| runnerTags | +0.039 |
| remoteUnrezzed | +0.038 |
| rezDebt | +0.034 |
| unfunded | -0.030 |
| hand | +0.030 |
| deck:core-criminal | +0.026 |
| rdIce | +0.023 |
| oddsHQ | -0.021 |
| oddsRemote | +0.018 |
| deck:core-jinteki | -0.007 |
| turn | -0.007 |
| economyAssets | -0.006 |
| runnerHand | +0.005 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

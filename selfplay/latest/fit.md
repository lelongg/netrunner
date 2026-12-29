# Learned evaluation fit

418003 positions from 27357 games · train 333930, holdout 84073 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.3 % | 64.8 % |
| holdout | 0.549 | 0.648 | 71.7 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.639 | 64.7 % |
| turns 5-8 | 21314 | 0.585 | 69.3 % |
| turns 9-12 | 19362 | 0.517 | 74.5 % |
| turns 13+ | 21555 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.204 |
| runnerPointsToWin | +0.204 |
| deck:core-weyland | +0.194 |
| points | +0.191 |
| pointsToWin | -0.191 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.110 |
| agendasInHand | -0.091 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.086 |
| runnerRig | -0.084 |
| deck | +0.083 |
| agendaPointsInHand | -0.071 |
| creditLead | +0.069 |
| oddsRD | -0.068 |
| remoteIce | +0.067 |
| deck:core-hb | +0.066 |
| deck:core-shaper | +0.064 |
| archivesAgendas | -0.062 |
| runnerBreakers | -0.062 |
| threatLoss | -0.057 |
| runnerCredits | -0.054 |
| remotes | -0.050 |
| hqUnrezzed | +0.044 |
| runnerTags | +0.041 |
| remoteUnrezzed | +0.039 |
| credits | +0.039 |
| rezDebt | +0.035 |
| unfunded | -0.033 |
| hand | +0.029 |
| rdIce | +0.029 |
| deck:core-criminal | +0.023 |
| oddsHQ | -0.022 |
| oddsRemote | +0.018 |
| turn | -0.010 |
| deck:core-jinteki | -0.008 |
| economyAssets | -0.003 |
| runnerHand | +0.003 |
| rdUnrezzed | -0.003 |
| badPub | +0.000 |

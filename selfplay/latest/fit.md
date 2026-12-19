# Learned evaluation fit

418076 positions from 27357 games · train 334078, holdout 83998 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.649 | 71.7 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.640 | 64.7 % |
| turns 5-8 | 21292 | 0.586 | 69.2 % |
| turns 9-12 | 19352 | 0.517 | 74.5 % |
| turns 13+ | 21512 | 0.448 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.255 |
| runnerPoints | -0.200 |
| runnerPointsToWin | +0.200 |
| deck:core-weyland | +0.195 |
| pointsToWin | -0.191 |
| points | +0.191 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.114 |
| rdDensity | -0.113 |
| agendasInHand | -0.092 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.087 |
| runnerRig | -0.084 |
| deck | +0.083 |
| remoteIce | +0.073 |
| agendaPointsInHand | -0.072 |
| creditLead | +0.069 |
| oddsRD | -0.068 |
| runnerBreakers | -0.062 |
| archivesAgendas | -0.061 |
| deck:core-shaper | +0.061 |
| deck:core-hb | +0.060 |
| threatLoss | -0.057 |
| runnerCredits | -0.052 |
| remotes | -0.050 |
| hqUnrezzed | +0.047 |
| remoteUnrezzed | +0.041 |
| credits | +0.039 |
| runnerTags | +0.039 |
| unfunded | -0.038 |
| rezDebt | +0.031 |
| hand | +0.029 |
| rdIce | +0.028 |
| deck:core-criminal | +0.027 |
| oddsRemote | +0.019 |
| oddsHQ | -0.019 |
| turn | -0.011 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.004 |
| economyAssets | -0.003 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

# Learned evaluation fit

418429 positions from 27357 games · train 334224, holdout 84205 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.549 | 0.647 | 71.7 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.640 | 64.8 % |
| turns 5-8 | 21312 | 0.586 | 69.3 % |
| turns 9-12 | 19424 | 0.518 | 74.5 % |
| turns 13+ | 21627 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.254 |
| runnerPoints | -0.201 |
| runnerPointsToWin | +0.201 |
| deck:core-weyland | +0.197 |
| pointsToWin | -0.194 |
| points | +0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.115 |
| rdDensity | -0.114 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.091 |
| deck | +0.087 |
| runnerCoverage | -0.085 |
| runnerRig | -0.083 |
| remoteIce | +0.072 |
| agendaPointsInHand | -0.072 |
| oddsRD | -0.071 |
| creditLead | +0.070 |
| deck:core-shaper | +0.064 |
| deck:core-hb | +0.062 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.059 |
| threatLoss | -0.054 |
| remotes | -0.054 |
| runnerCredits | -0.052 |
| hqUnrezzed | +0.045 |
| credits | +0.041 |
| runnerTags | +0.039 |
| remoteUnrezzed | +0.039 |
| rezDebt | +0.034 |
| unfunded | -0.034 |
| hand | +0.030 |
| deck:core-criminal | +0.028 |
| rdIce | +0.022 |
| oddsRemote | +0.019 |
| oddsHQ | -0.019 |
| turn | -0.014 |
| deck:core-jinteki | -0.009 |
| economyAssets | -0.008 |
| runnerHand | +0.003 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

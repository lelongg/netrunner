# Learned evaluation fit

418568 positions from 27357 games · train 334292, holdout 84276 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.1 % | 64.7 % |
| holdout | 0.549 | 0.649 | 71.7 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21837 | 0.640 | 64.7 % |
| turns 5-8 | 21307 | 0.586 | 69.2 % |
| turns 9-12 | 19416 | 0.518 | 74.6 % |
| turns 13+ | 21716 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.251 |
| runnerPointsToWin | +0.201 |
| runnerPoints | -0.201 |
| deck:core-weyland | +0.195 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.114 |
| rdDensity | -0.111 |
| runnerCoverage | -0.090 |
| runnerRig | -0.090 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.088 |
| deck | +0.084 |
| agendaPointsInHand | -0.071 |
| remoteIce | +0.071 |
| creditLead | +0.071 |
| oddsRD | -0.067 |
| archivesAgendas | -0.065 |
| runnerBreakers | -0.060 |
| deck:core-hb | +0.059 |
| deck:core-shaper | +0.059 |
| threatLoss | -0.056 |
| runnerCredits | -0.056 |
| remotes | -0.051 |
| hqUnrezzed | +0.047 |
| runnerTags | +0.041 |
| remoteUnrezzed | +0.040 |
| credits | +0.039 |
| rezDebt | +0.036 |
| unfunded | -0.030 |
| hand | +0.030 |
| deck:core-criminal | +0.029 |
| rdIce | +0.025 |
| oddsRemote | +0.020 |
| oddsHQ | -0.018 |
| turn | -0.012 |
| deck:core-jinteki | -0.007 |
| economyAssets | -0.004 |
| rdUnrezzed | +0.000 |
| runnerHand | -0.000 |
| badPub | +0.000 |

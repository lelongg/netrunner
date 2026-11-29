# Learned evaluation fit

417934 positions from 27357 games · train 333973, holdout 83961 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.650 | 71.7 % | 64.6 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.641 | 64.5 % |
| turns 5-8 | 21284 | 0.586 | 69.3 % |
| turns 9-12 | 19322 | 0.517 | 74.5 % |
| turns 13+ | 21514 | 0.449 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.255 |
| runnerPointsToWin | +0.201 |
| runnerPoints | -0.201 |
| deck:core-weyland | +0.198 |
| pointsToWin | -0.193 |
| points | +0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.117 |
| rdDensity | -0.116 |
| agendasInHand | -0.091 |
| deck:core-anarch | -0.089 |
| deck | +0.088 |
| runnerRig | -0.087 |
| runnerCoverage | -0.086 |
| remoteIce | +0.073 |
| agendaPointsInHand | -0.071 |
| creditLead | +0.069 |
| oddsRD | -0.068 |
| archivesAgendas | -0.063 |
| deck:core-shaper | +0.062 |
| runnerBreakers | -0.061 |
| deck:core-hb | +0.060 |
| threatLoss | -0.059 |
| runnerCredits | -0.054 |
| remotes | -0.053 |
| hqUnrezzed | +0.044 |
| remoteUnrezzed | +0.043 |
| runnerTags | +0.040 |
| credits | +0.039 |
| rezDebt | +0.036 |
| unfunded | -0.034 |
| hand | +0.028 |
| deck:core-criminal | +0.026 |
| rdIce | +0.023 |
| oddsRemote | +0.019 |
| oddsHQ | -0.017 |
| turn | -0.008 |
| deck:core-jinteki | -0.007 |
| runnerHand | +0.004 |
| economyAssets | -0.002 |
| rdUnrezzed | +0.001 |
| badPub | +0.000 |

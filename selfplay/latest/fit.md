# Learned evaluation fit

418054 positions from 27357 games · train 334041, holdout 84013 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.1 % | 64.7 % |
| holdout | 0.549 | 0.648 | 71.7 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.640 | 64.6 % |
| turns 5-8 | 21296 | 0.586 | 69.3 % |
| turns 9-12 | 19369 | 0.516 | 74.7 % |
| turns 13+ | 21507 | 0.449 | 78.9 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.252 |
| runnerPointsToWin | +0.199 |
| runnerPoints | -0.199 |
| deck:core-weyland | +0.194 |
| pointsToWin | -0.193 |
| points | +0.193 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.116 |
| hqIce | +0.110 |
| agendasInHand | -0.089 |
| deck:core-anarch | -0.089 |
| runnerRig | -0.086 |
| runnerCoverage | -0.086 |
| deck | +0.085 |
| agendaPointsInHand | -0.071 |
| creditLead | +0.070 |
| remoteIce | +0.070 |
| oddsRD | -0.069 |
| archivesAgendas | -0.066 |
| deck:core-shaper | +0.065 |
| deck:core-hb | +0.062 |
| threatLoss | -0.061 |
| runnerBreakers | -0.060 |
| runnerCredits | -0.052 |
| remotes | -0.050 |
| hqUnrezzed | +0.043 |
| credits | +0.042 |
| remoteUnrezzed | +0.040 |
| rezDebt | +0.040 |
| runnerTags | +0.039 |
| unfunded | -0.030 |
| hand | +0.029 |
| rdIce | +0.027 |
| deck:core-criminal | +0.023 |
| oddsHQ | -0.020 |
| oddsRemote | +0.019 |
| turn | -0.013 |
| deck:core-jinteki | -0.008 |
| runnerHand | +0.004 |
| economyAssets | -0.003 |
| rdUnrezzed | -0.002 |
| badPub | +0.000 |

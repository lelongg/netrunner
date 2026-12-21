# Learned evaluation fit

418355 positions from 27357 games · train 334176, holdout 84179 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.1 % | 64.7 % |
| holdout | 0.549 | 0.649 | 71.7 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.7 % |
| turns 5-8 | 21308 | 0.586 | 69.3 % |
| turns 9-12 | 19405 | 0.519 | 74.4 % |
| turns 13+ | 21623 | 0.449 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.251 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| pointsToWin | -0.194 |
| points | +0.194 |
| deck:core-weyland | +0.192 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.131 |
| hqIce | +0.114 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.087 |
| agendasInHand | -0.087 |
| runnerCoverage | -0.087 |
| runnerRig | -0.084 |
| deck | +0.083 |
| remoteIce | +0.069 |
| creditLead | +0.068 |
| agendaPointsInHand | -0.068 |
| oddsRD | -0.067 |
| archivesAgendas | -0.065 |
| deck:core-hb | +0.063 |
| deck:core-shaper | +0.061 |
| runnerBreakers | -0.060 |
| threatLoss | -0.058 |
| runnerCredits | -0.055 |
| remotes | -0.049 |
| hqUnrezzed | +0.045 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.040 |
| credits | +0.038 |
| unfunded | -0.036 |
| rezDebt | +0.034 |
| hand | +0.028 |
| deck:core-criminal | +0.025 |
| rdIce | +0.025 |
| oddsRemote | +0.020 |
| oddsHQ | -0.015 |
| turn | -0.015 |
| economyAssets | -0.008 |
| deck:core-jinteki | -0.008 |
| runnerHand | +0.003 |
| rdUnrezzed | +0.002 |
| badPub | +0.000 |

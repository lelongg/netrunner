# Learned evaluation fit

418141 positions from 27357 games · train 333970, holdout 84171 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.549 | 0.647 | 71.8 % | 65.1 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21839 | 0.639 | 64.8 % |
| turns 5-8 | 21310 | 0.586 | 69.3 % |
| turns 9-12 | 19406 | 0.519 | 74.5 % |
| turns 13+ | 21616 | 0.450 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.250 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| points | +0.194 |
| pointsToWin | -0.194 |
| deck:core-weyland | +0.192 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.108 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.089 |
| runnerCoverage | -0.088 |
| deck | +0.084 |
| runnerRig | -0.082 |
| remoteIce | +0.071 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.069 |
| oddsRD | -0.068 |
| deck:core-hb | +0.063 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.060 |
| deck:core-shaper | +0.059 |
| threatLoss | -0.058 |
| runnerCredits | -0.053 |
| remotes | -0.052 |
| hqUnrezzed | +0.043 |
| runnerTags | +0.040 |
| credits | +0.039 |
| remoteUnrezzed | +0.039 |
| rezDebt | +0.036 |
| unfunded | -0.033 |
| deck:core-criminal | +0.029 |
| rdIce | +0.029 |
| hand | +0.028 |
| oddsHQ | -0.022 |
| oddsRemote | +0.020 |
| turn | -0.011 |
| economyAssets | -0.009 |
| deck:core-jinteki | -0.008 |
| rdUnrezzed | -0.005 |
| runnerHand | +0.002 |
| badPub | +0.000 |

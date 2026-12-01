# Learned evaluation fit

417947 positions from 27357 games · train 333853, holdout 84094 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21832 | 0.639 | 64.9 % |
| turns 5-8 | 21279 | 0.585 | 69.3 % |
| turns 9-12 | 19362 | 0.516 | 74.6 % |
| turns 13+ | 21621 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.261 |
| runnerPoints | -0.201 |
| runnerPointsToWin | +0.201 |
| pointsToWin | -0.194 |
| points | +0.194 |
| deck:core-weyland | +0.193 |
| threatGain | +0.176 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.131 |
| hqIce | +0.118 |
| rdDensity | -0.113 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.090 |
| deck | +0.089 |
| runnerCoverage | -0.086 |
| runnerRig | -0.085 |
| oddsRD | -0.072 |
| agendaPointsInHand | -0.071 |
| remoteIce | +0.070 |
| creditLead | +0.068 |
| deck:core-hb | +0.066 |
| deck:core-shaper | +0.065 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.060 |
| threatLoss | -0.058 |
| runnerCredits | -0.052 |
| remotes | -0.051 |
| hqUnrezzed | +0.043 |
| remoteUnrezzed | +0.041 |
| runnerTags | +0.039 |
| credits | +0.039 |
| rezDebt | +0.033 |
| unfunded | -0.033 |
| hand | +0.029 |
| rdIce | +0.026 |
| deck:core-criminal | +0.026 |
| oddsRemote | +0.019 |
| oddsHQ | -0.017 |
| turn | -0.011 |
| economyAssets | -0.004 |
| runnerHand | +0.003 |
| deck:core-jinteki | -0.002 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

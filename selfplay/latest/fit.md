# Learned evaluation fit

418047 positions from 27357 games · train 334064, holdout 83983 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.549 | 0.650 | 71.8 % | 64.6 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21840 | 0.639 | 64.8 % |
| turns 5-8 | 21284 | 0.586 | 69.3 % |
| turns 9-12 | 19366 | 0.517 | 74.5 % |
| turns 13+ | 21493 | 0.449 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.196 |
| pointsToWin | -0.191 |
| points | +0.191 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.120 |
| rdDensity | -0.113 |
| agendasInHand | -0.091 |
| deck:core-anarch | -0.090 |
| runnerRig | -0.089 |
| runnerCoverage | -0.085 |
| deck | +0.085 |
| agendaPointsInHand | -0.073 |
| creditLead | +0.069 |
| remoteIce | +0.069 |
| oddsRD | -0.069 |
| deck:core-hb | +0.065 |
| deck:core-shaper | +0.063 |
| archivesAgendas | -0.063 |
| runnerBreakers | -0.060 |
| threatLoss | -0.057 |
| remotes | -0.054 |
| runnerCredits | -0.051 |
| hqUnrezzed | +0.044 |
| runnerTags | +0.042 |
| rezDebt | +0.041 |
| credits | +0.040 |
| remoteUnrezzed | +0.037 |
| hand | +0.032 |
| unfunded | -0.028 |
| deck:core-criminal | +0.026 |
| rdIce | +0.025 |
| oddsHQ | -0.018 |
| oddsRemote | +0.017 |
| deck:core-jinteki | -0.009 |
| turn | -0.009 |
| rdUnrezzed | -0.005 |
| runnerHand | +0.004 |
| economyAssets | -0.004 |
| badPub | +0.000 |

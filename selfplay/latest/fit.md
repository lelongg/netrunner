# Learned evaluation fit

418399 positions from 27357 games · train 334364, holdout 84035 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21835 | 0.640 | 64.7 % |
| turns 5-8 | 21296 | 0.585 | 69.3 % |
| turns 9-12 | 19374 | 0.517 | 74.6 % |
| turns 13+ | 21530 | 0.449 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.201 |
| runnerPointsToWin | +0.201 |
| points | +0.193 |
| pointsToWin | -0.193 |
| deck:core-weyland | +0.193 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.113 |
| hqIce | +0.110 |
| deck | +0.088 |
| agendasInHand | -0.087 |
| runnerCoverage | -0.086 |
| deck:core-anarch | -0.086 |
| runnerRig | -0.082 |
| remoteIce | +0.076 |
| oddsRD | -0.069 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.068 |
| deck:core-hb | +0.065 |
| runnerBreakers | -0.063 |
| archivesAgendas | -0.062 |
| deck:core-shaper | +0.058 |
| threatLoss | -0.056 |
| runnerCredits | -0.054 |
| remotes | -0.054 |
| hqUnrezzed | +0.042 |
| remoteUnrezzed | +0.041 |
| runnerTags | +0.040 |
| credits | +0.038 |
| rezDebt | +0.033 |
| unfunded | -0.032 |
| rdIce | +0.028 |
| hand | +0.028 |
| deck:core-criminal | +0.026 |
| oddsHQ | -0.022 |
| oddsRemote | +0.020 |
| turn | -0.014 |
| deck:core-jinteki | -0.006 |
| runnerHand | +0.004 |
| economyAssets | -0.003 |
| rdUnrezzed | -0.000 |
| badPub | +0.000 |

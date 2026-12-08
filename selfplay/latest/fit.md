# Learned evaluation fit

418133 positions from 27357 games · train 333993, holdout 84140 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.5 % |
| holdout | 0.548 | 0.649 | 71.8 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.9 % |
| turns 5-8 | 21303 | 0.585 | 69.3 % |
| turns 9-12 | 19412 | 0.516 | 74.7 % |
| turns 13+ | 21582 | 0.450 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.251 |
| runnerPointsToWin | +0.200 |
| runnerPoints | -0.200 |
| points | +0.195 |
| pointsToWin | -0.195 |
| deck:core-weyland | +0.195 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.131 |
| rdDensity | -0.116 |
| hqIce | +0.114 |
| agendasInHand | -0.089 |
| runnerCoverage | -0.088 |
| deck | +0.088 |
| deck:core-anarch | -0.087 |
| runnerRig | -0.085 |
| remoteIce | +0.071 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.066 |
| oddsRD | -0.066 |
| archivesAgendas | -0.064 |
| deck:core-shaper | +0.064 |
| runnerBreakers | -0.061 |
| deck:core-hb | +0.060 |
| threatLoss | -0.057 |
| remotes | -0.056 |
| runnerCredits | -0.053 |
| hqUnrezzed | +0.045 |
| remoteUnrezzed | +0.045 |
| runnerTags | +0.039 |
| credits | +0.036 |
| unfunded | -0.035 |
| rezDebt | +0.034 |
| rdIce | +0.030 |
| hand | +0.029 |
| deck:core-criminal | +0.022 |
| oddsRemote | +0.020 |
| oddsHQ | -0.017 |
| turn | -0.012 |
| deck:core-jinteki | -0.008 |
| economyAssets | -0.006 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.000 |
| badPub | +0.000 |

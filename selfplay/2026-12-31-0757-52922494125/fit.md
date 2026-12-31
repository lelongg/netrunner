# Learned evaluation fit

418251 positions from 27357 games · train 334276, holdout 83975 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.5 % |
| holdout | 0.550 | 0.650 | 71.7 % | 64.5 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21837 | 0.640 | 64.7 % |
| turns 5-8 | 21280 | 0.585 | 69.3 % |
| turns 9-12 | 19333 | 0.517 | 74.6 % |
| turns 13+ | 21525 | 0.452 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.258 |
| runnerPointsToWin | +0.200 |
| runnerPoints | -0.200 |
| points | +0.195 |
| pointsToWin | -0.195 |
| deck:core-weyland | +0.195 |
| threatGain | +0.176 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.132 |
| rdDensity | -0.115 |
| hqIce | +0.112 |
| deck:core-anarch | -0.088 |
| runnerRig | -0.088 |
| agendasInHand | -0.085 |
| runnerCoverage | -0.085 |
| deck | +0.084 |
| oddsRD | -0.072 |
| creditLead | +0.070 |
| remoteIce | +0.067 |
| agendaPointsInHand | -0.067 |
| deck:core-hb | +0.064 |
| deck:core-shaper | +0.064 |
| archivesAgendas | -0.061 |
| threatLoss | -0.060 |
| runnerBreakers | -0.060 |
| remotes | -0.055 |
| runnerCredits | -0.050 |
| credits | +0.042 |
| remoteUnrezzed | +0.041 |
| hqUnrezzed | +0.041 |
| runnerTags | +0.039 |
| rezDebt | +0.036 |
| unfunded | -0.033 |
| hand | +0.028 |
| rdIce | +0.025 |
| deck:core-criminal | +0.024 |
| oddsRemote | +0.020 |
| oddsHQ | -0.019 |
| turn | -0.014 |
| deck:core-jinteki | -0.005 |
| rdUnrezzed | -0.005 |
| runnerHand | +0.004 |
| economyAssets | -0.003 |
| badPub | +0.000 |

# Learned evaluation fit

418151 positions from 27357 games · train 334127, holdout 84024 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.547 | 0.648 | 71.9 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21839 | 0.638 | 64.8 % |
| turns 5-8 | 21297 | 0.584 | 69.5 % |
| turns 9-12 | 19371 | 0.516 | 74.6 % |
| turns 13+ | 21517 | 0.447 | 79.0 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.201 |
| runnerPointsToWin | +0.201 |
| points | +0.193 |
| pointsToWin | -0.193 |
| deck:core-weyland | +0.192 |
| threatGain | +0.176 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.118 |
| rdDensity | -0.116 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.088 |
| deck | +0.084 |
| runnerRig | -0.083 |
| agendaPointsInHand | -0.072 |
| oddsRD | -0.070 |
| creditLead | +0.069 |
| deck:core-shaper | +0.067 |
| remoteIce | +0.067 |
| deck:core-hb | +0.064 |
| archivesAgendas | -0.064 |
| runnerBreakers | -0.062 |
| threatLoss | -0.055 |
| runnerCredits | -0.055 |
| remotes | -0.054 |
| hqUnrezzed | +0.050 |
| runnerTags | +0.041 |
| remoteUnrezzed | +0.040 |
| credits | +0.038 |
| rezDebt | +0.035 |
| unfunded | -0.033 |
| hand | +0.031 |
| rdIce | +0.025 |
| deck:core-criminal | +0.021 |
| oddsRemote | +0.018 |
| oddsHQ | -0.016 |
| turn | -0.012 |
| runnerHand | +0.005 |
| deck:core-jinteki | -0.004 |
| economyAssets | +0.002 |
| rdUnrezzed | +0.002 |
| badPub | +0.000 |

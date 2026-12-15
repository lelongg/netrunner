# Learned evaluation fit

418162 positions from 27357 games · train 334201, holdout 83961 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.7 % |
| holdout | 0.548 | 0.649 | 71.9 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.9 % |
| turns 5-8 | 21297 | 0.584 | 69.5 % |
| turns 9-12 | 19344 | 0.515 | 74.8 % |
| turns 13+ | 21477 | 0.450 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.255 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.197 |
| points | +0.192 |
| pointsToWin | -0.192 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.128 |
| hqIce | +0.113 |
| rdDensity | -0.111 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.088 |
| runnerRig | -0.087 |
| deck | +0.086 |
| runnerCoverage | -0.083 |
| remoteIce | +0.070 |
| oddsRD | -0.069 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.067 |
| archivesAgendas | -0.065 |
| deck:core-shaper | +0.061 |
| runnerBreakers | -0.059 |
| deck:core-hb | +0.059 |
| threatLoss | -0.058 |
| remotes | -0.053 |
| runnerCredits | -0.051 |
| hqUnrezzed | +0.046 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.039 |
| credits | +0.039 |
| rezDebt | +0.034 |
| unfunded | -0.033 |
| hand | +0.029 |
| rdIce | +0.027 |
| deck:core-criminal | +0.026 |
| oddsHQ | -0.019 |
| oddsRemote | +0.019 |
| turn | -0.009 |
| runnerHand | +0.006 |
| economyAssets | -0.005 |
| deck:core-jinteki | -0.004 |
| rdUnrezzed | -0.002 |
| badPub | +0.000 |

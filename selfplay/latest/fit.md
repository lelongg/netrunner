# Learned evaluation fit

418444 positions from 27357 games · train 334271, holdout 84173 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.8 % |
| holdout | 0.548 | 0.647 | 71.8 % | 65.1 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21840 | 0.638 | 65.0 % |
| turns 5-8 | 21294 | 0.584 | 69.3 % |
| turns 9-12 | 19387 | 0.516 | 74.5 % |
| turns 13+ | 21652 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.196 |
| pointsToWin | -0.192 |
| points | +0.192 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.131 |
| rdDensity | -0.109 |
| hqIce | +0.108 |
| deck:core-anarch | -0.091 |
| agendasInHand | -0.088 |
| runnerCoverage | -0.087 |
| runnerRig | -0.085 |
| deck | +0.080 |
| oddsRD | -0.071 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.068 |
| deck:core-shaper | +0.067 |
| remoteIce | +0.066 |
| deck:core-hb | +0.062 |
| runnerBreakers | -0.060 |
| archivesAgendas | -0.060 |
| threatLoss | -0.060 |
| runnerCredits | -0.052 |
| remotes | -0.050 |
| hqUnrezzed | +0.044 |
| runnerTags | +0.040 |
| credits | +0.039 |
| rezDebt | +0.038 |
| remoteUnrezzed | +0.037 |
| unfunded | -0.031 |
| hand | +0.029 |
| rdIce | +0.028 |
| deck:core-criminal | +0.024 |
| oddsRemote | +0.019 |
| oddsHQ | -0.017 |
| turn | -0.009 |
| deck:core-jinteki | -0.006 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.002 |
| economyAssets | -0.001 |
| badPub | +0.000 |

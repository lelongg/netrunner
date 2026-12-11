# Learned evaluation fit

417854 positions from 27357 games · train 333596, holdout 84258 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.547 | 0.648 | 71.9 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.7 % |
| turns 5-8 | 21317 | 0.584 | 69.4 % |
| turns 9-12 | 19410 | 0.515 | 74.8 % |
| turns 13+ | 21688 | 0.448 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.203 |
| runnerPointsToWin | +0.203 |
| points | +0.192 |
| pointsToWin | -0.192 |
| deck:core-weyland | +0.191 |
| threatGain | +0.174 |
| remoteProgress | +0.134 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.118 |
| rdDensity | -0.108 |
| agendasInHand | -0.089 |
| deck:core-anarch | -0.086 |
| runnerCoverage | -0.084 |
| deck | +0.084 |
| runnerRig | -0.082 |
| agendaPointsInHand | -0.071 |
| oddsRD | -0.071 |
| creditLead | +0.069 |
| remoteIce | +0.068 |
| deck:core-hb | +0.065 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.060 |
| deck:core-shaper | +0.059 |
| threatLoss | -0.058 |
| runnerCredits | -0.053 |
| remotes | -0.051 |
| hqUnrezzed | +0.044 |
| runnerTags | +0.041 |
| credits | +0.039 |
| remoteUnrezzed | +0.038 |
| rezDebt | +0.036 |
| unfunded | -0.032 |
| hand | +0.027 |
| deck:core-criminal | +0.026 |
| rdIce | +0.023 |
| oddsRemote | +0.019 |
| oddsHQ | -0.016 |
| turn | -0.009 |
| runnerHand | +0.005 |
| deck:core-jinteki | -0.004 |
| economyAssets | -0.003 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

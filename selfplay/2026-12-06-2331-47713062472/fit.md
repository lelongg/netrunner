# Learned evaluation fit

418212 positions from 27357 games · train 334128, holdout 84084 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.548 | 0.647 | 71.8 % | 65.1 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.638 | 65.0 % |
| turns 5-8 | 21294 | 0.585 | 69.3 % |
| turns 9-12 | 19399 | 0.516 | 74.7 % |
| turns 13+ | 21550 | 0.450 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.260 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.199 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.113 |
| rdDensity | -0.109 |
| deck:core-anarch | -0.089 |
| runnerCoverage | -0.088 |
| agendasInHand | -0.088 |
| runnerRig | -0.086 |
| deck | +0.081 |
| remoteIce | +0.070 |
| agendaPointsInHand | -0.070 |
| oddsRD | -0.068 |
| creditLead | +0.067 |
| deck:core-shaper | +0.063 |
| runnerBreakers | -0.062 |
| threatLoss | -0.060 |
| archivesAgendas | -0.060 |
| deck:core-hb | +0.059 |
| runnerCredits | -0.051 |
| remotes | -0.050 |
| runnerTags | +0.039 |
| credits | +0.039 |
| rezDebt | +0.039 |
| remoteUnrezzed | +0.038 |
| hqUnrezzed | +0.038 |
| unfunded | -0.033 |
| hand | +0.027 |
| deck:core-criminal | +0.025 |
| rdIce | +0.022 |
| oddsRemote | +0.020 |
| oddsHQ | -0.019 |
| turn | -0.008 |
| deck:core-jinteki | -0.003 |
| runnerHand | +0.002 |
| rdUnrezzed | +0.001 |
| economyAssets | -0.000 |
| badPub | +0.000 |

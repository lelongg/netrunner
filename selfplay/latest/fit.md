# Learned evaluation fit

418535 positions from 27357 games · train 334385, holdout 84150 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.547 | 0.646 | 71.9 % | 65.2 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.637 | 65.0 % |
| turns 5-8 | 21308 | 0.584 | 69.4 % |
| turns 9-12 | 19399 | 0.515 | 74.7 % |
| turns 13+ | 21600 | 0.449 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.203 |
| runnerPointsToWin | +0.203 |
| deck:core-weyland | +0.196 |
| pointsToWin | -0.193 |
| points | +0.193 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.110 |
| agendasInHand | -0.089 |
| deck:core-anarch | -0.088 |
| deck | +0.087 |
| runnerRig | -0.086 |
| runnerCoverage | -0.085 |
| agendaPointsInHand | -0.071 |
| remoteIce | +0.071 |
| oddsRD | -0.068 |
| creditLead | +0.067 |
| deck:core-hb | +0.065 |
| deck:core-shaper | +0.062 |
| runnerBreakers | -0.059 |
| threatLoss | -0.056 |
| runnerCredits | -0.055 |
| archivesAgendas | -0.055 |
| hqUnrezzed | +0.048 |
| remotes | -0.046 |
| runnerTags | +0.041 |
| remoteUnrezzed | +0.036 |
| credits | +0.036 |
| rezDebt | +0.035 |
| unfunded | -0.035 |
| hand | +0.030 |
| deck:core-criminal | +0.025 |
| rdIce | +0.021 |
| oddsRemote | +0.020 |
| oddsHQ | -0.019 |
| deck:core-jinteki | -0.008 |
| turn | -0.008 |
| economyAssets | -0.005 |
| runnerHand | +0.003 |
| rdUnrezzed | -0.000 |
| badPub | +0.000 |

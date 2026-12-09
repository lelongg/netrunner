# Learned evaluation fit

417785 positions from 27357 games · train 333611, holdout 84174 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.540 | 0.649 | 72.3 % | 64.7 % |
| holdout | 0.551 | 0.650 | 71.7 % | 64.6 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21840 | 0.640 | 64.7 % |
| turns 5-8 | 21309 | 0.587 | 69.1 % |
| turns 9-12 | 19396 | 0.518 | 74.6 % |
| turns 13+ | 21629 | 0.453 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.261 |
| runnerPoints | -0.203 |
| runnerPointsToWin | +0.203 |
| deck:core-weyland | +0.199 |
| pointsToWin | -0.191 |
| points | +0.191 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.113 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.088 |
| runnerRig | -0.087 |
| runnerCoverage | -0.086 |
| deck | +0.084 |
| creditLead | +0.069 |
| remoteIce | +0.068 |
| oddsRD | -0.068 |
| agendaPointsInHand | -0.068 |
| archivesAgendas | -0.063 |
| deck:core-shaper | +0.061 |
| deck:core-hb | +0.061 |
| runnerBreakers | -0.059 |
| threatLoss | -0.058 |
| runnerCredits | -0.055 |
| remotes | -0.049 |
| hqUnrezzed | +0.045 |
| runnerTags | +0.040 |
| remoteUnrezzed | +0.038 |
| credits | +0.038 |
| rezDebt | +0.037 |
| unfunded | -0.032 |
| hand | +0.028 |
| deck:core-criminal | +0.027 |
| rdIce | +0.024 |
| oddsHQ | -0.020 |
| oddsRemote | +0.017 |
| turn | -0.008 |
| deck:core-jinteki | -0.004 |
| runnerHand | +0.002 |
| rdUnrezzed | -0.001 |
| economyAssets | +0.000 |
| badPub | +0.000 |

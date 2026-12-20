# Learned evaluation fit

418358 positions from 27357 games · train 334185, holdout 84173 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.540 | 0.649 | 72.3 % | 64.7 % |
| holdout | 0.548 | 0.648 | 71.9 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21833 | 0.638 | 64.9 % |
| turns 5-8 | 21280 | 0.585 | 69.4 % |
| turns 9-12 | 19384 | 0.516 | 74.6 % |
| turns 13+ | 21676 | 0.448 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.198 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.113 |
| rdDensity | -0.109 |
| deck:core-anarch | -0.091 |
| agendasInHand | -0.089 |
| runnerCoverage | -0.089 |
| runnerRig | -0.085 |
| deck | +0.080 |
| oddsRD | -0.071 |
| creditLead | +0.070 |
| agendaPointsInHand | -0.069 |
| deck:core-shaper | +0.068 |
| remoteIce | +0.068 |
| deck:core-hb | +0.063 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.058 |
| remotes | -0.057 |
| threatLoss | -0.056 |
| runnerCredits | -0.055 |
| hqUnrezzed | +0.044 |
| remoteUnrezzed | +0.042 |
| runnerTags | +0.040 |
| credits | +0.039 |
| rezDebt | +0.035 |
| unfunded | -0.034 |
| hand | +0.025 |
| rdIce | +0.024 |
| deck:core-criminal | +0.022 |
| oddsHQ | -0.019 |
| oddsRemote | +0.019 |
| turn | -0.010 |
| deck:core-jinteki | -0.007 |
| economyAssets | -0.002 |
| runnerHand | +0.001 |
| rdUnrezzed | +0.000 |
| badPub | +0.000 |

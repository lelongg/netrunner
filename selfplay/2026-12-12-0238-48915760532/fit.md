# Learned evaluation fit

418543 positions from 27357 games · train 334189, holdout 84354 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.647 | 71.9 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.637 | 65.0 % |
| turns 5-8 | 21307 | 0.585 | 69.4 % |
| turns 9-12 | 19405 | 0.517 | 74.7 % |
| turns 13+ | 21799 | 0.448 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.201 |
| runnerPointsToWin | +0.201 |
| points | +0.193 |
| pointsToWin | -0.193 |
| deck:core-weyland | +0.193 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.111 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.088 |
| runnerRig | -0.087 |
| runnerCoverage | -0.086 |
| deck | +0.084 |
| remoteIce | +0.073 |
| agendaPointsInHand | -0.071 |
| creditLead | +0.069 |
| oddsRD | -0.069 |
| deck:core-hb | +0.063 |
| archivesAgendas | -0.062 |
| runnerBreakers | -0.061 |
| threatLoss | -0.059 |
| deck:core-shaper | +0.058 |
| runnerCredits | -0.055 |
| remotes | -0.049 |
| hqUnrezzed | +0.047 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.040 |
| credits | +0.038 |
| rezDebt | +0.037 |
| unfunded | -0.032 |
| deck:core-criminal | +0.030 |
| hand | +0.027 |
| rdIce | +0.023 |
| oddsRemote | +0.019 |
| oddsHQ | -0.015 |
| turn | -0.012 |
| runnerHand | +0.005 |
| deck:core-jinteki | -0.004 |
| economyAssets | -0.003 |
| rdUnrezzed | -0.002 |
| badPub | +0.000 |

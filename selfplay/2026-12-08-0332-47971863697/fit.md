# Learned evaluation fit

418407 positions from 27357 games · train 334278, holdout 84129 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.8 % |
| turns 5-8 | 21306 | 0.584 | 69.3 % |
| turns 9-12 | 19383 | 0.515 | 74.8 % |
| turns 13+ | 21597 | 0.449 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.258 |
| runnerPointsToWin | +0.202 |
| runnerPoints | -0.202 |
| deck:core-weyland | +0.194 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.131 |
| hqIce | +0.113 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.088 |
| agendasInHand | -0.087 |
| runnerCoverage | -0.086 |
| deck | +0.084 |
| runnerRig | -0.083 |
| oddsRD | -0.070 |
| agendaPointsInHand | -0.069 |
| remoteIce | +0.068 |
| creditLead | +0.068 |
| deck:core-hb | +0.063 |
| deck:core-shaper | +0.062 |
| archivesAgendas | -0.062 |
| runnerBreakers | -0.060 |
| threatLoss | -0.059 |
| runnerCredits | -0.052 |
| remotes | -0.052 |
| hqUnrezzed | +0.045 |
| remoteUnrezzed | +0.042 |
| runnerTags | +0.039 |
| credits | +0.039 |
| rezDebt | +0.036 |
| hand | +0.032 |
| unfunded | -0.031 |
| deck:core-criminal | +0.025 |
| rdIce | +0.023 |
| oddsHQ | -0.020 |
| oddsRemote | +0.020 |
| turn | -0.013 |
| runnerHand | +0.005 |
| economyAssets | -0.003 |
| deck:core-jinteki | -0.003 |
| rdUnrezzed | -0.002 |
| badPub | +0.000 |

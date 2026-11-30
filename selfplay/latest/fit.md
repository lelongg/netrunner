# Learned evaluation fit

418205 positions from 27357 games · train 334063, holdout 84142 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.547 | 0.647 | 71.8 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.637 | 64.9 % |
| turns 5-8 | 21306 | 0.583 | 69.5 % |
| turns 9-12 | 19370 | 0.516 | 74.5 % |
| turns 13+ | 21623 | 0.450 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.253 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.196 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.116 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.090 |
| runnerRig | -0.085 |
| runnerCoverage | -0.085 |
| deck | +0.084 |
| oddsRD | -0.071 |
| remoteIce | +0.070 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.068 |
| deck:core-shaper | +0.064 |
| archivesAgendas | -0.062 |
| threatLoss | -0.059 |
| deck:core-hb | +0.058 |
| runnerBreakers | -0.058 |
| remotes | -0.055 |
| runnerCredits | -0.054 |
| hqUnrezzed | +0.042 |
| runnerTags | +0.040 |
| remoteUnrezzed | +0.039 |
| rezDebt | +0.038 |
| credits | +0.038 |
| unfunded | -0.032 |
| hand | +0.031 |
| deck:core-criminal | +0.027 |
| rdIce | +0.022 |
| oddsRemote | +0.018 |
| oddsHQ | -0.017 |
| turn | -0.009 |
| deck:core-jinteki | -0.006 |
| economyAssets | -0.002 |
| rdUnrezzed | -0.002 |
| runnerHand | +0.001 |
| badPub | +0.000 |

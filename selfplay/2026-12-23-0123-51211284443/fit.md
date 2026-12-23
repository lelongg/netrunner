# Learned evaluation fit

418164 positions from 27357 games · train 334016, holdout 84148 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.550 | 0.650 | 71.6 % | 64.6 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.639 | 64.7 % |
| turns 5-8 | 21305 | 0.587 | 69.2 % |
| turns 9-12 | 19385 | 0.518 | 74.6 % |
| turns 13+ | 21617 | 0.454 | 78.4 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.253 |
| runnerPoints | -0.200 |
| runnerPointsToWin | +0.200 |
| deck:core-weyland | +0.194 |
| points | +0.191 |
| pointsToWin | -0.191 |
| threatGain | +0.174 |
| remoteProgress | +0.134 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.114 |
| rdDensity | -0.110 |
| deck:core-anarch | -0.090 |
| agendasInHand | -0.088 |
| runnerCoverage | -0.087 |
| runnerRig | -0.085 |
| deck | +0.083 |
| remoteIce | +0.070 |
| creditLead | +0.069 |
| agendaPointsInHand | -0.068 |
| oddsRD | -0.067 |
| runnerBreakers | -0.065 |
| archivesAgendas | -0.063 |
| deck:core-shaper | +0.063 |
| deck:core-hb | +0.059 |
| threatLoss | -0.059 |
| runnerCredits | -0.054 |
| remotes | -0.051 |
| remoteUnrezzed | +0.044 |
| hqUnrezzed | +0.042 |
| credits | +0.038 |
| runnerTags | +0.038 |
| rezDebt | +0.035 |
| unfunded | -0.034 |
| rdIce | +0.029 |
| hand | +0.027 |
| deck:core-criminal | +0.027 |
| oddsHQ | -0.019 |
| oddsRemote | +0.019 |
| turn | -0.010 |
| deck:core-jinteki | -0.005 |
| economyAssets | -0.004 |
| rdUnrezzed | -0.003 |
| runnerHand | +0.002 |
| badPub | +0.000 |

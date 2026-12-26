# Learned evaluation fit

418234 positions from 27357 games · train 333994, holdout 84240 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.547 | 0.645 | 71.9 % | 65.4 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21839 | 0.636 | 65.1 % |
| turns 5-8 | 21307 | 0.584 | 69.5 % |
| turns 9-12 | 19401 | 0.517 | 74.7 % |
| turns 13+ | 21693 | 0.449 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.426 |
| deck:core-nbn | -0.257 |
| runnerPointsToWin | +0.201 |
| runnerPoints | -0.201 |
| deck:core-weyland | +0.195 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.174 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.115 |
| rdDensity | -0.115 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.089 |
| runnerCoverage | -0.089 |
| deck | +0.085 |
| runnerRig | -0.084 |
| remoteIce | +0.073 |
| agendaPointsInHand | -0.072 |
| creditLead | +0.070 |
| oddsRD | -0.066 |
| archivesAgendas | -0.065 |
| runnerBreakers | -0.064 |
| deck:core-hb | +0.063 |
| deck:core-shaper | +0.062 |
| threatLoss | -0.057 |
| runnerCredits | -0.055 |
| remotes | -0.049 |
| hqUnrezzed | +0.046 |
| remoteUnrezzed | +0.043 |
| runnerTags | +0.040 |
| credits | +0.039 |
| unfunded | -0.035 |
| rezDebt | +0.034 |
| hand | +0.028 |
| deck:core-criminal | +0.027 |
| rdIce | +0.023 |
| oddsRemote | +0.020 |
| oddsHQ | -0.017 |
| turn | -0.011 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.002 |
| economyAssets | -0.002 |
| rdUnrezzed | +0.001 |
| badPub | +0.000 |

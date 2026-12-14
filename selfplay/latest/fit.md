# Learned evaluation fit

418288 positions from 27357 games · train 334013, holdout 84275 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.550 | 0.648 | 71.7 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.639 | 64.7 % |
| turns 5-8 | 21308 | 0.587 | 69.1 % |
| turns 9-12 | 19418 | 0.518 | 74.6 % |
| turns 13+ | 21708 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.258 |
| runnerPointsToWin | +0.202 |
| runnerPoints | -0.202 |
| deck:core-weyland | +0.195 |
| pointsToWin | -0.193 |
| points | +0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.112 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.091 |
| runnerCoverage | -0.088 |
| runnerRig | -0.087 |
| deck | +0.083 |
| agendaPointsInHand | -0.071 |
| remoteIce | +0.070 |
| creditLead | +0.067 |
| oddsRD | -0.065 |
| deck:core-shaper | +0.064 |
| deck:core-hb | +0.062 |
| archivesAgendas | -0.061 |
| runnerBreakers | -0.060 |
| threatLoss | -0.059 |
| runnerCredits | -0.050 |
| remotes | -0.046 |
| hqUnrezzed | +0.042 |
| runnerTags | +0.041 |
| credits | +0.039 |
| remoteUnrezzed | +0.039 |
| rezDebt | +0.036 |
| unfunded | -0.034 |
| deck:core-criminal | +0.028 |
| hand | +0.027 |
| rdIce | +0.024 |
| oddsHQ | -0.021 |
| oddsRemote | +0.019 |
| turn | -0.010 |
| runnerHand | +0.004 |
| deck:core-jinteki | -0.003 |
| rdUnrezzed | -0.002 |
| economyAssets | -0.002 |
| badPub | +0.000 |

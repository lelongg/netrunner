# Learned evaluation fit

418729 positions from 27357 games · train 334387, holdout 84342 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.648 | 71.7 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.639 | 64.8 % |
| turns 5-8 | 21317 | 0.586 | 69.2 % |
| turns 9-12 | 19426 | 0.519 | 74.5 % |
| turns 13+ | 21757 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.258 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.197 |
| points | +0.192 |
| pointsToWin | -0.192 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.113 |
| rdDensity | -0.112 |
| agendasInHand | -0.089 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.086 |
| runnerRig | -0.083 |
| deck | +0.082 |
| remoteIce | +0.074 |
| agendaPointsInHand | -0.071 |
| oddsRD | -0.071 |
| creditLead | +0.068 |
| deck:core-shaper | +0.063 |
| archivesAgendas | -0.063 |
| deck:core-hb | +0.062 |
| runnerBreakers | -0.061 |
| threatLoss | -0.057 |
| remotes | -0.053 |
| runnerCredits | -0.052 |
| hqUnrezzed | +0.045 |
| runnerTags | +0.041 |
| remoteUnrezzed | +0.040 |
| credits | +0.039 |
| unfunded | -0.036 |
| rezDebt | +0.036 |
| hand | +0.026 |
| deck:core-criminal | +0.024 |
| rdIce | +0.024 |
| oddsHQ | -0.021 |
| oddsRemote | +0.019 |
| turn | -0.011 |
| deck:core-jinteki | -0.006 |
| economyAssets | -0.005 |
| runnerHand | +0.005 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

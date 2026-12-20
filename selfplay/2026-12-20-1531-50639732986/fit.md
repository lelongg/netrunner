# Learned evaluation fit

418054 positions from 27357 games · train 333950, holdout 84104 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21839 | 0.639 | 64.7 % |
| turns 5-8 | 21278 | 0.585 | 69.4 % |
| turns 9-12 | 19338 | 0.517 | 74.6 % |
| turns 13+ | 21649 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.204 |
| runnerPointsToWin | +0.204 |
| points | +0.195 |
| pointsToWin | -0.195 |
| deck:core-weyland | +0.193 |
| threatGain | +0.176 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.114 |
| hqIce | +0.112 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.090 |
| runnerCoverage | -0.085 |
| runnerRig | -0.084 |
| deck | +0.082 |
| remoteIce | +0.071 |
| agendaPointsInHand | -0.071 |
| creditLead | +0.068 |
| oddsRD | -0.068 |
| deck:core-shaper | +0.067 |
| deck:core-hb | +0.065 |
| archivesAgendas | -0.061 |
| runnerBreakers | -0.060 |
| threatLoss | -0.057 |
| runnerCredits | -0.054 |
| remotes | -0.048 |
| hqUnrezzed | +0.046 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.040 |
| credits | +0.038 |
| unfunded | -0.035 |
| rezDebt | +0.035 |
| hand | +0.029 |
| deck:core-criminal | +0.025 |
| rdIce | +0.023 |
| oddsRemote | +0.019 |
| oddsHQ | -0.018 |
| turn | -0.013 |
| deck:core-jinteki | -0.006 |
| economyAssets | -0.005 |
| rdUnrezzed | +0.001 |
| runnerHand | +0.001 |
| badPub | +0.000 |

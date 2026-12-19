# Learned evaluation fit

418309 positions from 27357 games · train 334128, holdout 84181 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.1 % | 64.7 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.7 % |
| turns 5-8 | 21296 | 0.586 | 69.4 % |
| turns 9-12 | 19398 | 0.516 | 74.6 % |
| turns 13+ | 21644 | 0.451 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.255 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| pointsToWin | -0.193 |
| points | +0.193 |
| deck:core-weyland | +0.191 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.113 |
| rdDensity | -0.110 |
| runnerCoverage | -0.090 |
| agendasInHand | -0.087 |
| runnerRig | -0.086 |
| deck:core-anarch | -0.085 |
| deck | +0.083 |
| remoteIce | +0.070 |
| creditLead | +0.069 |
| agendaPointsInHand | -0.068 |
| oddsRD | -0.067 |
| deck:core-hb | +0.065 |
| runnerBreakers | -0.063 |
| deck:core-shaper | +0.063 |
| archivesAgendas | -0.061 |
| threatLoss | -0.056 |
| runnerCredits | -0.055 |
| remotes | -0.050 |
| hqUnrezzed | +0.046 |
| remoteUnrezzed | +0.042 |
| runnerTags | +0.039 |
| credits | +0.038 |
| unfunded | -0.037 |
| rezDebt | +0.030 |
| rdIce | +0.030 |
| hand | +0.028 |
| deck:core-criminal | +0.022 |
| oddsRemote | +0.020 |
| oddsHQ | -0.018 |
| turn | -0.011 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.004 |
| economyAssets | -0.002 |
| rdUnrezzed | +0.001 |
| badPub | +0.000 |

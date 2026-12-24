# Learned evaluation fit

418167 positions from 27357 games · train 333975, holdout 84192 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.540 | 0.649 | 72.3 % | 64.8 % |
| holdout | 0.548 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21840 | 0.639 | 64.8 % |
| turns 5-8 | 21301 | 0.586 | 69.2 % |
| turns 9-12 | 19364 | 0.517 | 74.5 % |
| turns 13+ | 21687 | 0.448 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.260 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.201 |
| points | +0.191 |
| pointsToWin | -0.191 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| rdDensity | -0.113 |
| hqIce | +0.111 |
| agendasInHand | -0.089 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.085 |
| deck | +0.085 |
| runnerRig | -0.084 |
| remoteIce | +0.070 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.068 |
| oddsRD | -0.067 |
| deck:core-shaper | +0.063 |
| archivesAgendas | -0.061 |
| deck:core-hb | +0.060 |
| runnerBreakers | -0.060 |
| threatLoss | -0.058 |
| runnerCredits | -0.053 |
| remotes | -0.052 |
| hqUnrezzed | +0.042 |
| remoteUnrezzed | +0.041 |
| credits | +0.039 |
| runnerTags | +0.038 |
| rezDebt | +0.037 |
| unfunded | -0.033 |
| rdIce | +0.027 |
| hand | +0.025 |
| deck:core-criminal | +0.024 |
| oddsHQ | -0.022 |
| oddsRemote | +0.018 |
| turn | -0.007 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.005 |
| rdUnrezzed | -0.004 |
| economyAssets | -0.002 |
| badPub | +0.000 |

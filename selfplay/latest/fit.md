# Learned evaluation fit

418135 positions from 27357 games · train 334111, holdout 84024 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.648 | 71.7 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21839 | 0.639 | 64.8 % |
| turns 5-8 | 21275 | 0.586 | 69.2 % |
| turns 9-12 | 19355 | 0.517 | 74.6 % |
| turns 13+ | 21555 | 0.452 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.258 |
| runnerPointsToWin | +0.203 |
| runnerPoints | -0.203 |
| deck:core-weyland | +0.195 |
| points | +0.191 |
| pointsToWin | -0.191 |
| threatGain | +0.173 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.117 |
| rdDensity | -0.109 |
| deck:core-anarch | -0.088 |
| agendasInHand | -0.087 |
| runnerCoverage | -0.086 |
| runnerRig | -0.083 |
| deck | +0.082 |
| oddsRD | -0.070 |
| agendaPointsInHand | -0.069 |
| remoteIce | +0.068 |
| creditLead | +0.067 |
| deck:core-hb | +0.064 |
| archivesAgendas | -0.063 |
| deck:core-shaper | +0.062 |
| runnerBreakers | -0.061 |
| threatLoss | -0.055 |
| remotes | -0.054 |
| runnerCredits | -0.052 |
| hqUnrezzed | +0.041 |
| runnerTags | +0.039 |
| credits | +0.039 |
| remoteUnrezzed | +0.038 |
| rezDebt | +0.034 |
| unfunded | -0.033 |
| hand | +0.028 |
| deck:core-criminal | +0.026 |
| rdIce | +0.023 |
| oddsHQ | -0.021 |
| oddsRemote | +0.019 |
| turn | -0.007 |
| deck:core-jinteki | -0.006 |
| economyAssets | -0.005 |
| runnerHand | +0.003 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

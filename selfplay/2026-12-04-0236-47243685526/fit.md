# Learned evaluation fit

418485 positions from 27357 games · train 334372, holdout 84113 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.549 | 0.650 | 71.7 % | 64.5 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21838 | 0.639 | 64.7 % |
| turns 5-8 | 21304 | 0.585 | 69.3 % |
| turns 9-12 | 19381 | 0.517 | 74.6 % |
| turns 13+ | 21590 | 0.452 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.203 |
| runnerPointsToWin | +0.203 |
| deck:core-weyland | +0.196 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.114 |
| rdDensity | -0.109 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.092 |
| runnerRig | -0.086 |
| runnerCoverage | -0.085 |
| deck | +0.084 |
| oddsRD | -0.072 |
| agendaPointsInHand | -0.071 |
| remoteIce | +0.069 |
| creditLead | +0.068 |
| deck:core-shaper | +0.064 |
| deck:core-hb | +0.063 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.061 |
| threatLoss | -0.055 |
| runnerCredits | -0.052 |
| remotes | -0.048 |
| hqUnrezzed | +0.047 |
| credits | +0.039 |
| runnerTags | +0.039 |
| remoteUnrezzed | +0.038 |
| rezDebt | +0.036 |
| unfunded | -0.031 |
| hand | +0.029 |
| deck:core-criminal | +0.027 |
| rdIce | +0.021 |
| oddsRemote | +0.018 |
| oddsHQ | -0.015 |
| turn | -0.012 |
| deck:core-jinteki | -0.006 |
| runnerHand | +0.004 |
| economyAssets | -0.001 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

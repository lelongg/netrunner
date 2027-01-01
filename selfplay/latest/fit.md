# Learned evaluation fit

418350 positions from 27357 games · train 334123, holdout 84227 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.8 % |
| holdout | 0.548 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.639 | 64.8 % |
| turns 5-8 | 21313 | 0.585 | 69.3 % |
| turns 9-12 | 19391 | 0.517 | 74.5 % |
| turns 13+ | 21681 | 0.449 | 78.9 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.200 |
| pointsToWin | -0.192 |
| points | +0.192 |
| threatGain | +0.175 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.113 |
| rdDensity | -0.109 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.089 |
| runnerCoverage | -0.086 |
| deck | +0.084 |
| runnerRig | -0.083 |
| remoteIce | +0.073 |
| agendaPointsInHand | -0.071 |
| oddsRD | -0.069 |
| creditLead | +0.066 |
| deck:core-shaper | +0.063 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.059 |
| deck:core-hb | +0.059 |
| threatLoss | -0.057 |
| remotes | -0.054 |
| runnerCredits | -0.052 |
| hqUnrezzed | +0.046 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.040 |
| credits | +0.037 |
| rezDebt | +0.036 |
| unfunded | -0.035 |
| hand | +0.028 |
| deck:core-criminal | +0.025 |
| rdIce | +0.024 |
| oddsHQ | -0.018 |
| oddsRemote | +0.018 |
| turn | -0.010 |
| deck:core-jinteki | -0.006 |
| runnerHand | +0.005 |
| economyAssets | -0.003 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

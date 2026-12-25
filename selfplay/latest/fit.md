# Learned evaluation fit

418510 positions from 27357 games · train 334376, holdout 84134 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.548 | 0.648 | 71.9 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21839 | 0.639 | 64.9 % |
| turns 5-8 | 21300 | 0.585 | 69.4 % |
| turns 9-12 | 19373 | 0.517 | 74.6 % |
| turns 13+ | 21622 | 0.449 | 78.9 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.426 |
| deck:core-nbn | -0.255 |
| runnerPointsToWin | +0.201 |
| runnerPoints | -0.201 |
| deck:core-weyland | +0.197 |
| pointsToWin | -0.193 |
| points | +0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.113 |
| hqIce | +0.112 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.087 |
| deck | +0.084 |
| runnerRig | -0.083 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.069 |
| remoteIce | +0.068 |
| oddsRD | -0.067 |
| archivesAgendas | -0.063 |
| deck:core-shaper | +0.063 |
| runnerBreakers | -0.062 |
| deck:core-hb | +0.061 |
| threatLoss | -0.054 |
| runnerCredits | -0.052 |
| remotes | -0.051 |
| hqUnrezzed | +0.043 |
| runnerTags | +0.041 |
| credits | +0.039 |
| remoteUnrezzed | +0.039 |
| rezDebt | +0.037 |
| unfunded | -0.035 |
| hand | +0.029 |
| deck:core-criminal | +0.025 |
| rdIce | +0.023 |
| oddsHQ | -0.019 |
| oddsRemote | +0.018 |
| turn | -0.010 |
| deck:core-jinteki | -0.008 |
| runnerHand | +0.003 |
| rdUnrezzed | -0.001 |
| economyAssets | +0.000 |
| badPub | +0.000 |

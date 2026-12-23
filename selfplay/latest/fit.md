# Learned evaluation fit

418485 positions from 27357 games · train 334239, holdout 84246 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.639 | 64.8 % |
| turns 5-8 | 21312 | 0.586 | 69.3 % |
| turns 9-12 | 19410 | 0.517 | 74.6 % |
| turns 13+ | 21682 | 0.449 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.201 |
| runnerPointsToWin | +0.201 |
| deck:core-weyland | +0.194 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.117 |
| rdDensity | -0.110 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.087 |
| runnerCoverage | -0.087 |
| runnerRig | -0.086 |
| deck | +0.084 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.069 |
| remoteIce | +0.066 |
| oddsRD | -0.065 |
| archivesAgendas | -0.065 |
| deck:core-hb | +0.065 |
| deck:core-shaper | +0.064 |
| runnerBreakers | -0.062 |
| threatLoss | -0.059 |
| runnerCredits | -0.054 |
| remotes | -0.047 |
| hqUnrezzed | +0.044 |
| credits | +0.039 |
| remoteUnrezzed | +0.038 |
| runnerTags | +0.038 |
| rezDebt | +0.036 |
| unfunded | -0.033 |
| hand | +0.031 |
| rdIce | +0.023 |
| deck:core-criminal | +0.023 |
| oddsRemote | +0.020 |
| oddsHQ | -0.018 |
| turn | -0.011 |
| economyAssets | -0.008 |
| deck:core-jinteki | -0.008 |
| runnerHand | +0.003 |
| rdUnrezzed | +0.002 |
| badPub | +0.000 |

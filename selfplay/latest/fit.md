# Learned evaluation fit

418335 positions from 27357 games · train 334221, holdout 84114 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.549 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.639 | 64.8 % |
| turns 5-8 | 21314 | 0.585 | 69.3 % |
| turns 9-12 | 19385 | 0.517 | 74.7 % |
| turns 13+ | 21572 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.258 |
| runnerPoints | -0.200 |
| runnerPointsToWin | +0.200 |
| points | +0.194 |
| pointsToWin | -0.194 |
| deck:core-weyland | +0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.113 |
| hqIce | +0.110 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.089 |
| runnerCoverage | -0.087 |
| deck | +0.085 |
| runnerRig | -0.084 |
| remoteIce | +0.072 |
| oddsRD | -0.070 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.067 |
| deck:core-hb | +0.065 |
| deck:core-shaper | +0.064 |
| runnerBreakers | -0.063 |
| archivesAgendas | -0.059 |
| remotes | -0.056 |
| threatLoss | -0.056 |
| runnerCredits | -0.053 |
| hqUnrezzed | +0.045 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.039 |
| credits | +0.037 |
| rezDebt | +0.035 |
| unfunded | -0.030 |
| hand | +0.030 |
| deck:core-criminal | +0.025 |
| rdIce | +0.024 |
| oddsHQ | -0.020 |
| oddsRemote | +0.019 |
| economyAssets | -0.009 |
| turn | -0.008 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

# Learned evaluation fit

418684 positions from 27357 games · train 334364, holdout 84320 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.540 | 0.649 | 72.3 % | 64.8 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.639 | 64.8 % |
| turns 5-8 | 21310 | 0.585 | 69.4 % |
| turns 9-12 | 19391 | 0.518 | 74.5 % |
| turns 13+ | 21777 | 0.450 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.203 |
| runnerPointsToWin | +0.203 |
| deck:core-weyland | +0.199 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.109 |
| rdDensity | -0.108 |
| deck:core-anarch | -0.091 |
| runnerCoverage | -0.088 |
| agendasInHand | -0.087 |
| runnerRig | -0.085 |
| deck | +0.080 |
| oddsRD | -0.072 |
| remoteIce | +0.069 |
| agendaPointsInHand | -0.068 |
| deck:core-shaper | +0.068 |
| creditLead | +0.067 |
| archivesAgendas | -0.062 |
| runnerBreakers | -0.061 |
| deck:core-hb | +0.060 |
| threatLoss | -0.056 |
| runnerCredits | -0.051 |
| remotes | -0.049 |
| hqUnrezzed | +0.041 |
| credits | +0.039 |
| runnerTags | +0.039 |
| remoteUnrezzed | +0.038 |
| rezDebt | +0.036 |
| unfunded | -0.032 |
| hand | +0.027 |
| rdIce | +0.022 |
| deck:core-criminal | +0.022 |
| oddsHQ | -0.019 |
| oddsRemote | +0.018 |
| turn | -0.010 |
| deck:core-jinteki | -0.007 |
| economyAssets | -0.005 |
| runnerHand | +0.003 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

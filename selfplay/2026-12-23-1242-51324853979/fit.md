# Learned evaluation fit

418591 positions from 27357 games · train 334339, holdout 84252 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.638 | 64.9 % |
| turns 5-8 | 21317 | 0.585 | 69.3 % |
| turns 9-12 | 19402 | 0.516 | 74.6 % |
| turns 13+ | 21690 | 0.448 | 78.9 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| pointsToWin | -0.195 |
| points | +0.195 |
| deck:core-weyland | +0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.131 |
| rdDensity | -0.113 |
| hqIce | +0.111 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.089 |
| runnerRig | -0.088 |
| runnerCoverage | -0.087 |
| deck | +0.085 |
| remoteIce | +0.074 |
| agendaPointsInHand | -0.069 |
| oddsRD | -0.068 |
| creditLead | +0.067 |
| deck:core-hb | +0.064 |
| deck:core-shaper | +0.064 |
| archivesAgendas | -0.061 |
| runnerBreakers | -0.059 |
| threatLoss | -0.058 |
| runnerCredits | -0.053 |
| remotes | -0.053 |
| hqUnrezzed | +0.046 |
| remoteUnrezzed | +0.043 |
| runnerTags | +0.039 |
| credits | +0.038 |
| rezDebt | +0.036 |
| unfunded | -0.034 |
| hand | +0.030 |
| rdIce | +0.025 |
| deck:core-criminal | +0.024 |
| oddsHQ | -0.021 |
| oddsRemote | +0.020 |
| turn | -0.011 |
| deck:core-jinteki | -0.005 |
| rdUnrezzed | -0.004 |
| runnerHand | +0.003 |
| economyAssets | -0.000 |
| badPub | +0.000 |

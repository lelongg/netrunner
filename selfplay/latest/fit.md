# Learned evaluation fit

417071 positions from 27257 games · train 333227, holdout 83844 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.1 % | 64.7 % |
| holdout | 0.548 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21759 | 0.638 | 64.9 % |
| turns 5-8 | 21221 | 0.585 | 69.4 % |
| turns 9-12 | 19309 | 0.516 | 74.6 % |
| turns 13+ | 21555 | 0.451 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.253 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| points | +0.194 |
| pointsToWin | -0.194 |
| deck:core-weyland | +0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.131 |
| hqIce | +0.115 |
| rdDensity | -0.110 |
| agendasInHand | -0.091 |
| runnerRig | -0.091 |
| deck:core-anarch | -0.089 |
| runnerCoverage | -0.085 |
| deck | +0.083 |
| remoteIce | +0.069 |
| creditLead | +0.068 |
| agendaPointsInHand | -0.067 |
| oddsRD | -0.066 |
| deck:core-shaper | +0.065 |
| deck:core-hb | +0.064 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.059 |
| threatLoss | -0.058 |
| runnerCredits | -0.052 |
| remotes | -0.049 |
| hqUnrezzed | +0.046 |
| runnerTags | +0.040 |
| credits | +0.039 |
| remoteUnrezzed | +0.037 |
| rezDebt | +0.036 |
| unfunded | -0.035 |
| hand | +0.030 |
| rdIce | +0.029 |
| deck:core-criminal | +0.023 |
| oddsRemote | +0.020 |
| oddsHQ | -0.017 |
| turn | -0.013 |
| economyAssets | -0.009 |
| deck:core-jinteki | -0.009 |
| runnerHand | +0.003 |
| rdUnrezzed | +0.001 |
| badPub | +0.000 |

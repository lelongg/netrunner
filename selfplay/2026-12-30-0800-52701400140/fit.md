# Learned evaluation fit

418572 positions from 27357 games · train 334324, holdout 84248 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.8 % |
| holdout | 0.548 | 0.647 | 71.7 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21836 | 0.638 | 64.7 % |
| turns 5-8 | 21295 | 0.585 | 69.3 % |
| turns 9-12 | 19375 | 0.518 | 74.4 % |
| turns 13+ | 21742 | 0.450 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.256 |
| runnerPointsToWin | +0.201 |
| runnerPoints | -0.201 |
| deck:core-weyland | +0.198 |
| pointsToWin | -0.193 |
| points | +0.193 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.113 |
| rdDensity | -0.110 |
| agendasInHand | -0.090 |
| runnerCoverage | -0.088 |
| runnerRig | -0.086 |
| deck | +0.085 |
| deck:core-anarch | -0.084 |
| remoteIce | +0.074 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.069 |
| oddsRD | -0.068 |
| deck:core-shaper | +0.063 |
| runnerBreakers | -0.062 |
| archivesAgendas | -0.061 |
| deck:core-hb | +0.059 |
| threatLoss | -0.055 |
| runnerCredits | -0.053 |
| remotes | -0.050 |
| hqUnrezzed | +0.043 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.039 |
| credits | +0.039 |
| rezDebt | +0.035 |
| unfunded | -0.034 |
| hand | +0.028 |
| rdIce | +0.026 |
| deck:core-criminal | +0.021 |
| oddsRemote | +0.018 |
| oddsHQ | -0.016 |
| turn | -0.011 |
| deck:core-jinteki | -0.006 |
| runnerHand | +0.005 |
| rdUnrezzed | -0.003 |
| economyAssets | -0.000 |
| badPub | +0.000 |

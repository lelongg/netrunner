# Learned evaluation fit

418352 positions from 27357 games · train 334093, holdout 84259 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.548 | 0.648 | 71.9 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.638 | 64.8 % |
| turns 5-8 | 21313 | 0.585 | 69.4 % |
| turns 9-12 | 19407 | 0.517 | 74.5 % |
| turns 13+ | 21696 | 0.447 | 79.0 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.254 |
| runnerPoints | -0.204 |
| runnerPointsToWin | +0.204 |
| deck:core-weyland | +0.197 |
| pointsToWin | -0.192 |
| points | +0.192 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.114 |
| rdDensity | -0.112 |
| deck:core-anarch | -0.094 |
| agendasInHand | -0.088 |
| runnerCoverage | -0.087 |
| runnerRig | -0.086 |
| deck | +0.082 |
| remoteIce | +0.071 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.070 |
| oddsRD | -0.067 |
| deck:core-shaper | +0.065 |
| runnerBreakers | -0.063 |
| deck:core-hb | +0.062 |
| archivesAgendas | -0.061 |
| threatLoss | -0.057 |
| remotes | -0.055 |
| runnerCredits | -0.053 |
| hqUnrezzed | +0.046 |
| credits | +0.041 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.038 |
| rezDebt | +0.037 |
| unfunded | -0.033 |
| deck:core-criminal | +0.028 |
| hand | +0.028 |
| rdIce | +0.025 |
| oddsHQ | -0.020 |
| oddsRemote | +0.019 |
| turn | -0.010 |
| deck:core-jinteki | -0.009 |
| rdUnrezzed | -0.004 |
| runnerHand | +0.002 |
| economyAssets | -0.000 |
| badPub | +0.000 |

# Learned evaluation fit

418244 positions from 27357 games · train 334137, holdout 84107 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.648 | 72.2 % | 64.9 % |
| holdout | 0.551 | 0.651 | 71.5 % | 64.5 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21840 | 0.642 | 64.5 % |
| turns 5-8 | 21302 | 0.588 | 69.0 % |
| turns 9-12 | 19376 | 0.519 | 74.3 % |
| turns 13+ | 21589 | 0.452 | 78.5 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.200 |
| runnerPointsToWin | +0.200 |
| deck:core-weyland | +0.198 |
| pointsToWin | -0.192 |
| points | +0.192 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.115 |
| hqIce | +0.110 |
| deck:core-anarch | -0.091 |
| agendasInHand | -0.088 |
| deck | +0.087 |
| runnerCoverage | -0.086 |
| runnerRig | -0.082 |
| agendaPointsInHand | -0.069 |
| oddsRD | -0.068 |
| creditLead | +0.067 |
| remoteIce | +0.067 |
| archivesAgendas | -0.065 |
| deck:core-shaper | +0.062 |
| runnerBreakers | -0.062 |
| deck:core-hb | +0.061 |
| threatLoss | -0.059 |
| runnerCredits | -0.054 |
| remotes | -0.048 |
| runnerTags | +0.043 |
| hqUnrezzed | +0.042 |
| remoteUnrezzed | +0.040 |
| rezDebt | +0.038 |
| credits | +0.037 |
| unfunded | -0.030 |
| deck:core-criminal | +0.028 |
| rdIce | +0.028 |
| hand | +0.026 |
| oddsHQ | -0.021 |
| oddsRemote | +0.020 |
| turn | -0.011 |
| deck:core-jinteki | -0.006 |
| rdUnrezzed | -0.006 |
| economyAssets | -0.005 |
| runnerHand | +0.004 |
| badPub | +0.000 |

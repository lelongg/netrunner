# Learned evaluation fit

418009 positions from 27357 games · train 333964, holdout 84045 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.548 | 0.648 | 71.8 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21837 | 0.638 | 64.9 % |
| turns 5-8 | 21288 | 0.585 | 69.4 % |
| turns 9-12 | 19380 | 0.517 | 74.6 % |
| turns 13+ | 21540 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.257 |
| runnerPointsToWin | +0.200 |
| runnerPoints | -0.200 |
| pointsToWin | -0.193 |
| points | +0.193 |
| deck:core-weyland | +0.193 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.116 |
| rdDensity | -0.111 |
| deck:core-anarch | -0.093 |
| runnerCoverage | -0.089 |
| agendasInHand | -0.088 |
| runnerRig | -0.086 |
| deck | +0.082 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.069 |
| deck:core-hb | +0.068 |
| deck:core-shaper | +0.067 |
| oddsRD | -0.067 |
| remoteIce | +0.065 |
| archivesAgendas | -0.063 |
| runnerBreakers | -0.062 |
| threatLoss | -0.055 |
| runnerCredits | -0.053 |
| remotes | -0.053 |
| hqUnrezzed | +0.043 |
| remoteUnrezzed | +0.041 |
| credits | +0.039 |
| runnerTags | +0.039 |
| rezDebt | +0.036 |
| unfunded | -0.028 |
| hand | +0.028 |
| rdIce | +0.025 |
| deck:core-criminal | +0.024 |
| oddsHQ | -0.022 |
| oddsRemote | +0.019 |
| turn | -0.012 |
| deck:core-jinteki | -0.007 |
| economyAssets | -0.005 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.003 |
| badPub | +0.000 |

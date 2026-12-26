# Learned evaluation fit

416772 positions from 27257 games · train 333119, holdout 83653 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.649 | 71.9 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21758 | 0.638 | 64.9 % |
| turns 5-8 | 21208 | 0.583 | 69.5 % |
| turns 9-12 | 19283 | 0.516 | 74.7 % |
| turns 13+ | 21404 | 0.451 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.256 |
| runnerPointsToWin | +0.203 |
| runnerPoints | -0.203 |
| deck:core-weyland | +0.200 |
| points | +0.192 |
| pointsToWin | -0.192 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.110 |
| agendasInHand | -0.088 |
| deck:core-anarch | -0.087 |
| runnerRig | -0.086 |
| runnerCoverage | -0.085 |
| deck | +0.081 |
| creditLead | +0.071 |
| agendaPointsInHand | -0.068 |
| oddsRD | -0.068 |
| remoteIce | +0.068 |
| deck:core-hb | +0.063 |
| deck:core-shaper | +0.062 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.059 |
| threatLoss | -0.056 |
| runnerCredits | -0.053 |
| remotes | -0.048 |
| hqUnrezzed | +0.043 |
| credits | +0.041 |
| runnerTags | +0.039 |
| remoteUnrezzed | +0.038 |
| rezDebt | +0.036 |
| unfunded | -0.032 |
| hand | +0.028 |
| deck:core-criminal | +0.024 |
| rdIce | +0.022 |
| oddsHQ | -0.022 |
| oddsRemote | +0.019 |
| deck:core-jinteki | -0.010 |
| turn | -0.008 |
| economyAssets | -0.006 |
| runnerHand | +0.005 |
| rdUnrezzed | -0.002 |
| badPub | +0.000 |

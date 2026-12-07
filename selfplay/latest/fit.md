# Learned evaluation fit

418302 positions from 27357 games · train 334237, holdout 84065 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.548 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21835 | 0.639 | 64.8 % |
| turns 5-8 | 21284 | 0.585 | 69.4 % |
| turns 9-12 | 19359 | 0.517 | 74.5 % |
| turns 13+ | 21587 | 0.448 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.198 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.134 |
| remoteAgendaPoints | +0.131 |
| hqIce | +0.114 |
| rdDensity | -0.110 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.087 |
| runnerCoverage | -0.086 |
| runnerRig | -0.086 |
| deck | +0.082 |
| oddsRD | -0.071 |
| creditLead | +0.071 |
| agendaPointsInHand | -0.070 |
| remoteIce | +0.069 |
| runnerBreakers | -0.063 |
| archivesAgendas | -0.063 |
| deck:core-shaper | +0.060 |
| deck:core-hb | +0.059 |
| threatLoss | -0.059 |
| runnerCredits | -0.056 |
| remotes | -0.053 |
| hqUnrezzed | +0.043 |
| remoteUnrezzed | +0.043 |
| runnerTags | +0.041 |
| credits | +0.039 |
| rezDebt | +0.037 |
| unfunded | -0.032 |
| hand | +0.032 |
| deck:core-criminal | +0.028 |
| rdIce | +0.022 |
| oddsRemote | +0.019 |
| oddsHQ | -0.015 |
| turn | -0.012 |
| economyAssets | -0.006 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.001 |
| rdUnrezzed | +0.001 |
| badPub | +0.000 |

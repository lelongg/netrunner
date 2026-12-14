# Learned evaluation fit

418449 positions from 27357 games · train 334399, holdout 84050 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.540 | 0.648 | 72.3 % | 64.9 % |
| holdout | 0.550 | 0.649 | 71.7 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21837 | 0.640 | 64.6 % |
| turns 5-8 | 21299 | 0.586 | 69.2 % |
| turns 9-12 | 19387 | 0.518 | 74.6 % |
| turns 13+ | 21527 | 0.451 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.426 |
| deck:core-nbn | -0.255 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.195 |
| points | +0.191 |
| pointsToWin | -0.191 |
| threatGain | +0.175 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.128 |
| hqIce | +0.113 |
| rdDensity | -0.110 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.089 |
| runnerCoverage | -0.089 |
| runnerRig | -0.086 |
| deck | +0.080 |
| creditLead | +0.070 |
| remoteIce | +0.069 |
| agendaPointsInHand | -0.068 |
| oddsRD | -0.067 |
| archivesAgendas | -0.064 |
| runnerBreakers | -0.063 |
| deck:core-shaper | +0.063 |
| deck:core-hb | +0.063 |
| threatLoss | -0.057 |
| runnerCredits | -0.056 |
| remotes | -0.053 |
| hqUnrezzed | +0.043 |
| runnerTags | +0.040 |
| remoteUnrezzed | +0.040 |
| credits | +0.039 |
| rezDebt | +0.038 |
| unfunded | -0.030 |
| deck:core-criminal | +0.025 |
| rdIce | +0.025 |
| hand | +0.025 |
| oddsRemote | +0.018 |
| oddsHQ | -0.018 |
| economyAssets | -0.010 |
| deck:core-jinteki | -0.007 |
| turn | -0.005 |
| runnerHand | +0.002 |
| rdUnrezzed | -0.000 |
| badPub | +0.000 |

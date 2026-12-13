# Learned evaluation fit

418876 positions from 27357 games · train 334569, holdout 84307 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.550 | 0.648 | 71.6 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21837 | 0.640 | 64.8 % |
| turns 5-8 | 21306 | 0.586 | 69.2 % |
| turns 9-12 | 19423 | 0.518 | 74.3 % |
| turns 13+ | 21741 | 0.452 | 78.5 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.258 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.197 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.176 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| rdDensity | -0.109 |
| hqIce | +0.105 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.087 |
| runnerRig | -0.084 |
| runnerCoverage | -0.083 |
| deck | +0.082 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.069 |
| remoteIce | +0.068 |
| oddsRD | -0.066 |
| deck:core-hb | +0.065 |
| archivesAgendas | -0.064 |
| deck:core-shaper | +0.062 |
| threatLoss | -0.060 |
| runnerBreakers | -0.057 |
| runnerCredits | -0.054 |
| remotes | -0.048 |
| hqUnrezzed | +0.043 |
| remoteUnrezzed | +0.041 |
| credits | +0.039 |
| runnerTags | +0.038 |
| rezDebt | +0.036 |
| unfunded | -0.032 |
| rdIce | +0.026 |
| hand | +0.026 |
| deck:core-criminal | +0.026 |
| oddsRemote | +0.019 |
| oddsHQ | -0.015 |
| turn | -0.011 |
| deck:core-jinteki | -0.008 |
| economyAssets | -0.006 |
| rdUnrezzed | -0.002 |
| runnerHand | +0.002 |
| badPub | +0.000 |

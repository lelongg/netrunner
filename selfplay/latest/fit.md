# Learned evaluation fit

418153 positions from 27357 games · train 334075, holdout 84078 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.547 | 0.647 | 72.0 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.636 | 65.1 % |
| turns 5-8 | 21305 | 0.583 | 69.5 % |
| turns 9-12 | 19383 | 0.515 | 74.8 % |
| turns 13+ | 21549 | 0.448 | 78.9 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.254 |
| runnerPointsToWin | +0.203 |
| runnerPoints | -0.203 |
| deck:core-weyland | +0.196 |
| points | +0.196 |
| pointsToWin | -0.196 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.111 |
| rdDensity | -0.109 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.090 |
| runnerCoverage | -0.088 |
| runnerRig | -0.083 |
| deck | +0.083 |
| remoteIce | +0.070 |
| creditLead | +0.070 |
| oddsRD | -0.069 |
| agendaPointsInHand | -0.069 |
| deck:core-shaper | +0.066 |
| deck:core-hb | +0.065 |
| runnerBreakers | -0.061 |
| archivesAgendas | -0.057 |
| runnerCredits | -0.054 |
| threatLoss | -0.054 |
| remotes | -0.051 |
| hqUnrezzed | +0.044 |
| credits | +0.039 |
| remoteUnrezzed | +0.039 |
| runnerTags | +0.037 |
| rezDebt | +0.036 |
| unfunded | -0.034 |
| hand | +0.028 |
| deck:core-criminal | +0.025 |
| rdIce | +0.024 |
| oddsRemote | +0.020 |
| oddsHQ | -0.017 |
| turn | -0.011 |
| deck:core-jinteki | -0.010 |
| economyAssets | -0.004 |
| runnerHand | +0.003 |
| rdUnrezzed | +0.000 |
| badPub | +0.000 |

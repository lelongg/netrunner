# Learned evaluation fit

418204 positions from 27357 games · train 334100, holdout 84104 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.1 % | 64.7 % |
| holdout | 0.550 | 0.649 | 71.6 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.640 | 64.7 % |
| turns 5-8 | 21289 | 0.587 | 69.1 % |
| turns 9-12 | 19380 | 0.519 | 74.3 % |
| turns 13+ | 21594 | 0.451 | 78.6 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.425 |
| deck:core-nbn | -0.253 |
| runnerPoints | -0.199 |
| runnerPointsToWin | +0.199 |
| points | +0.194 |
| pointsToWin | -0.194 |
| deck:core-weyland | +0.192 |
| threatGain | +0.176 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| hqIce | +0.112 |
| rdDensity | -0.111 |
| agendasInHand | -0.090 |
| deck:core-anarch | -0.088 |
| deck | +0.086 |
| runnerCoverage | -0.085 |
| runnerRig | -0.084 |
| agendaPointsInHand | -0.070 |
| remoteIce | +0.069 |
| oddsRD | -0.069 |
| creditLead | +0.069 |
| deck:core-shaper | +0.062 |
| deck:core-hb | +0.062 |
| archivesAgendas | -0.061 |
| runnerBreakers | -0.060 |
| runnerCredits | -0.055 |
| threatLoss | -0.053 |
| remotes | -0.052 |
| hqUnrezzed | +0.045 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.039 |
| credits | +0.038 |
| unfunded | -0.036 |
| rezDebt | +0.035 |
| hand | +0.030 |
| deck:core-criminal | +0.025 |
| rdIce | +0.023 |
| oddsHQ | -0.019 |
| oddsRemote | +0.018 |
| turn | -0.013 |
| economyAssets | -0.007 |
| runnerHand | +0.005 |
| deck:core-jinteki | -0.005 |
| rdUnrezzed | -0.001 |
| badPub | +0.000 |

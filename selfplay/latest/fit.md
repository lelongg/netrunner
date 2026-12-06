# Learned evaluation fit

418361 positions from 27357 games · train 334209, holdout 84152 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.547 | 0.648 | 71.9 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.638 | 64.9 % |
| turns 5-8 | 21282 | 0.584 | 69.5 % |
| turns 9-12 | 19388 | 0.515 | 74.6 % |
| turns 13+ | 21641 | 0.448 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.254 |
| runnerPointsToWin | +0.203 |
| runnerPoints | -0.203 |
| deck:core-weyland | +0.198 |
| pointsToWin | -0.191 |
| points | +0.191 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.128 |
| hqIce | +0.119 |
| rdDensity | -0.109 |
| deck:core-anarch | -0.090 |
| agendasInHand | -0.090 |
| runnerCoverage | -0.086 |
| runnerRig | -0.082 |
| deck | +0.082 |
| oddsRD | -0.072 |
| agendaPointsInHand | -0.071 |
| remoteIce | +0.069 |
| creditLead | +0.066 |
| archivesAgendas | -0.065 |
| deck:core-shaper | +0.063 |
| runnerBreakers | -0.063 |
| deck:core-hb | +0.061 |
| threatLoss | -0.055 |
| remotes | -0.054 |
| runnerCredits | -0.050 |
| hqUnrezzed | +0.042 |
| runnerTags | +0.041 |
| remoteUnrezzed | +0.038 |
| credits | +0.038 |
| rezDebt | +0.035 |
| unfunded | -0.035 |
| hand | +0.027 |
| deck:core-criminal | +0.026 |
| rdIce | +0.023 |
| oddsHQ | -0.020 |
| oddsRemote | +0.017 |
| deck:core-jinteki | -0.008 |
| turn | -0.007 |
| economyAssets | -0.006 |
| runnerHand | +0.003 |
| rdUnrezzed | -0.002 |
| badPub | +0.000 |

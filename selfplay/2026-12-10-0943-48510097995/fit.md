# Learned evaluation fit

418131 positions from 27357 games · train 333987, holdout 84144 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.547 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.638 | 64.8 % |
| turns 5-8 | 21298 | 0.585 | 69.3 % |
| turns 9-12 | 19379 | 0.515 | 74.7 % |
| turns 13+ | 21624 | 0.448 | 78.9 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.254 |
| runnerPointsToWin | +0.202 |
| runnerPoints | -0.202 |
| points | +0.193 |
| pointsToWin | -0.193 |
| deck:core-weyland | +0.191 |
| threatGain | +0.177 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.131 |
| hqIce | +0.116 |
| rdDensity | -0.113 |
| deck:core-anarch | -0.090 |
| agendasInHand | -0.090 |
| runnerCoverage | -0.087 |
| deck | +0.086 |
| runnerRig | -0.085 |
| oddsRD | -0.071 |
| remoteIce | +0.070 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.069 |
| deck:core-shaper | +0.068 |
| archivesAgendas | -0.063 |
| deck:core-hb | +0.063 |
| runnerBreakers | -0.061 |
| threatLoss | -0.058 |
| remotes | -0.055 |
| runnerCredits | -0.051 |
| hqUnrezzed | +0.043 |
| runnerTags | +0.041 |
| credits | +0.041 |
| remoteUnrezzed | +0.040 |
| rezDebt | +0.035 |
| unfunded | -0.033 |
| hand | +0.030 |
| rdIce | +0.026 |
| deck:core-criminal | +0.021 |
| oddsHQ | -0.020 |
| oddsRemote | +0.020 |
| turn | -0.012 |
| runnerHand | +0.004 |
| deck:core-jinteki | -0.003 |
| rdUnrezzed | -0.002 |
| economyAssets | +0.002 |
| badPub | +0.000 |

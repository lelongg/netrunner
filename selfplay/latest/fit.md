# Learned evaluation fit

418363 positions from 27357 games · train 334092, holdout 84271 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.8 % |
| holdout | 0.548 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21843 | 0.638 | 64.8 % |
| turns 5-8 | 21317 | 0.585 | 69.4 % |
| turns 9-12 | 19411 | 0.516 | 74.6 % |
| turns 13+ | 21700 | 0.449 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.431 |
| deck:core-nbn | -0.251 |
| runnerPointsToWin | +0.204 |
| runnerPoints | -0.204 |
| deck:core-weyland | +0.192 |
| points | +0.191 |
| pointsToWin | -0.191 |
| threatGain | +0.176 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.111 |
| hqIce | +0.110 |
| agendasInHand | -0.089 |
| deck:core-anarch | -0.088 |
| runnerCoverage | -0.087 |
| runnerRig | -0.085 |
| deck | +0.082 |
| remoteIce | +0.072 |
| creditLead | +0.071 |
| oddsRD | -0.067 |
| agendaPointsInHand | -0.067 |
| deck:core-shaper | +0.063 |
| runnerBreakers | -0.061 |
| deck:core-hb | +0.060 |
| archivesAgendas | -0.060 |
| threatLoss | -0.057 |
| runnerCredits | -0.054 |
| remotes | -0.053 |
| hqUnrezzed | +0.042 |
| runnerTags | +0.042 |
| credits | +0.041 |
| remoteUnrezzed | +0.039 |
| rezDebt | +0.035 |
| unfunded | -0.033 |
| rdIce | +0.030 |
| hand | +0.030 |
| deck:core-criminal | +0.024 |
| oddsHQ | -0.019 |
| oddsRemote | +0.017 |
| turn | -0.010 |
| rdUnrezzed | -0.006 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.002 |
| economyAssets | -0.001 |
| badPub | +0.000 |

# Learned evaluation fit

418595 positions from 27357 games · train 334236, holdout 84359 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.651 | 72.1 % | 64.5 % |
| holdout | 0.550 | 0.649 | 71.7 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.639 | 64.7 % |
| turns 5-8 | 21313 | 0.588 | 69.3 % |
| turns 9-12 | 19436 | 0.519 | 74.5 % |
| turns 13+ | 21768 | 0.452 | 78.5 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.252 |
| runnerPointsToWin | +0.202 |
| runnerPoints | -0.202 |
| pointsToWin | -0.194 |
| points | +0.194 |
| deck:core-weyland | +0.191 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.116 |
| hqIce | +0.113 |
| agendasInHand | -0.088 |
| runnerCoverage | -0.088 |
| deck:core-anarch | -0.088 |
| deck | +0.086 |
| runnerRig | -0.082 |
| remoteIce | +0.070 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.069 |
| oddsRD | -0.069 |
| archivesAgendas | -0.066 |
| runnerBreakers | -0.065 |
| deck:core-hb | +0.062 |
| deck:core-shaper | +0.060 |
| threatLoss | -0.059 |
| runnerCredits | -0.053 |
| remotes | -0.051 |
| hqUnrezzed | +0.047 |
| remoteUnrezzed | +0.041 |
| runnerTags | +0.041 |
| credits | +0.040 |
| rezDebt | +0.035 |
| unfunded | -0.033 |
| hand | +0.029 |
| rdIce | +0.027 |
| deck:core-criminal | +0.026 |
| oddsRemote | +0.021 |
| oddsHQ | -0.020 |
| turn | -0.011 |
| economyAssets | -0.007 |
| deck:core-jinteki | -0.006 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.003 |
| badPub | +0.000 |

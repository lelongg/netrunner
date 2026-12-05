# Learned evaluation fit

417969 positions from 27357 games · train 333965, holdout 84004 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.550 | 0.650 | 71.7 % | 64.6 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.640 | 64.7 % |
| turns 5-8 | 21291 | 0.586 | 69.2 % |
| turns 9-12 | 19354 | 0.517 | 74.5 % |
| turns 13+ | 21517 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.428 |
| deck:core-nbn | -0.253 |
| runnerPointsToWin | +0.203 |
| runnerPoints | -0.203 |
| deck:core-weyland | +0.198 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.131 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.115 |
| rdDensity | -0.113 |
| agendasInHand | -0.091 |
| deck:core-anarch | -0.086 |
| deck | +0.085 |
| runnerCoverage | -0.084 |
| runnerRig | -0.084 |
| agendaPointsInHand | -0.073 |
| oddsRD | -0.071 |
| remoteIce | +0.070 |
| creditLead | +0.068 |
| deck:core-hb | +0.061 |
| runnerBreakers | -0.060 |
| deck:core-shaper | +0.060 |
| archivesAgendas | -0.060 |
| threatLoss | -0.058 |
| runnerCredits | -0.053 |
| remotes | -0.051 |
| hqUnrezzed | +0.045 |
| remoteUnrezzed | +0.040 |
| credits | +0.039 |
| runnerTags | +0.038 |
| rezDebt | +0.035 |
| unfunded | -0.032 |
| hand | +0.028 |
| deck:core-criminal | +0.025 |
| rdIce | +0.021 |
| oddsRemote | +0.018 |
| oddsHQ | -0.017 |
| deck:core-jinteki | -0.011 |
| turn | -0.009 |
| economyAssets | -0.006 |
| runnerHand | +0.006 |
| rdUnrezzed | +0.001 |
| badPub | +0.000 |

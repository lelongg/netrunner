# Learned evaluation fit

417750 positions from 27357 games · train 333553, holdout 84197 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.649 | 72.2 % | 64.7 % |
| holdout | 0.550 | 0.650 | 71.6 % | 64.6 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21841 | 0.641 | 64.7 % |
| turns 5-8 | 21302 | 0.588 | 69.0 % |
| turns 9-12 | 19396 | 0.519 | 74.4 % |
| turns 13+ | 21658 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.260 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.196 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.174 |
| remoteProgress | +0.133 |
| remoteAgendaPoints | +0.128 |
| rdDensity | -0.113 |
| hqIce | +0.109 |
| deck:core-anarch | -0.089 |
| agendasInHand | -0.088 |
| runnerCoverage | -0.086 |
| deck | +0.083 |
| runnerRig | -0.082 |
| remoteIce | +0.073 |
| agendaPointsInHand | -0.072 |
| creditLead | +0.068 |
| oddsRD | -0.067 |
| archivesAgendas | -0.067 |
| deck:core-shaper | +0.065 |
| deck:core-hb | +0.062 |
| threatLoss | -0.060 |
| runnerBreakers | -0.059 |
| runnerCredits | -0.051 |
| remotes | -0.049 |
| hqUnrezzed | +0.043 |
| remoteUnrezzed | +0.041 |
| credits | +0.040 |
| runnerTags | +0.038 |
| rezDebt | +0.035 |
| unfunded | -0.032 |
| hand | +0.028 |
| rdIce | +0.025 |
| deck:core-criminal | +0.023 |
| oddsRemote | +0.020 |
| oddsHQ | -0.019 |
| turn | -0.011 |
| runnerHand | +0.003 |
| economyAssets | +0.003 |
| deck:core-jinteki | -0.003 |
| rdUnrezzed | +0.000 |
| badPub | +0.000 |

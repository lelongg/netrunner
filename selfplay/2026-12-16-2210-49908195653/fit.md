# Learned evaluation fit

418066 positions from 27357 games · train 334040, holdout 84026 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.549 | 0.649 | 71.7 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21837 | 0.639 | 64.7 % |
| turns 5-8 | 21301 | 0.585 | 69.3 % |
| turns 9-12 | 19359 | 0.518 | 74.6 % |
| turns 13+ | 21529 | 0.449 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.433 |
| deck:core-nbn | -0.258 |
| runnerPointsToWin | +0.201 |
| runnerPoints | -0.201 |
| deck:core-weyland | +0.198 |
| points | +0.194 |
| pointsToWin | -0.194 |
| threatGain | +0.175 |
| remoteProgress | +0.134 |
| remoteAgendaPoints | +0.131 |
| rdDensity | -0.109 |
| hqIce | +0.109 |
| runnerRig | -0.092 |
| deck:core-anarch | -0.088 |
| agendasInHand | -0.085 |
| runnerCoverage | -0.084 |
| deck | +0.083 |
| remoteIce | +0.073 |
| creditLead | +0.069 |
| agendaPointsInHand | -0.067 |
| oddsRD | -0.066 |
| deck:core-shaper | +0.065 |
| archivesAgendas | -0.062 |
| deck:core-hb | +0.060 |
| runnerBreakers | -0.057 |
| threatLoss | -0.057 |
| runnerCredits | -0.056 |
| remotes | -0.051 |
| hqUnrezzed | +0.046 |
| remoteUnrezzed | +0.043 |
| runnerTags | +0.040 |
| credits | +0.037 |
| rezDebt | +0.036 |
| unfunded | -0.034 |
| hand | +0.031 |
| rdIce | +0.023 |
| deck:core-criminal | +0.021 |
| oddsHQ | -0.019 |
| oddsRemote | +0.019 |
| turn | -0.014 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.003 |
| economyAssets | -0.002 |
| rdUnrezzed | +0.000 |
| badPub | +0.000 |

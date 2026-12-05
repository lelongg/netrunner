# Learned evaluation fit

418022 positions from 27357 games · train 333878, holdout 84144 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.548 | 0.648 | 71.8 % | 64.9 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21840 | 0.638 | 64.9 % |
| turns 5-8 | 21300 | 0.585 | 69.3 % |
| turns 9-12 | 19400 | 0.517 | 74.6 % |
| turns 13+ | 21604 | 0.450 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.429 |
| deck:core-nbn | -0.257 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.198 |
| points | +0.191 |
| pointsToWin | -0.191 |
| threatGain | +0.174 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.112 |
| rdDensity | -0.109 |
| runnerRig | -0.092 |
| agendasInHand | -0.091 |
| deck:core-anarch | -0.090 |
| runnerCoverage | -0.087 |
| deck | +0.083 |
| remoteIce | +0.076 |
| agendaPointsInHand | -0.070 |
| creditLead | +0.069 |
| deck:core-shaper | +0.067 |
| oddsRD | -0.067 |
| archivesAgendas | -0.061 |
| runnerBreakers | -0.060 |
| deck:core-hb | +0.058 |
| threatLoss | -0.057 |
| runnerCredits | -0.054 |
| remotes | -0.053 |
| hqUnrezzed | +0.043 |
| remoteUnrezzed | +0.043 |
| runnerTags | +0.039 |
| credits | +0.039 |
| rezDebt | +0.035 |
| unfunded | -0.034 |
| rdIce | +0.030 |
| hand | +0.028 |
| deck:core-criminal | +0.021 |
| oddsRemote | +0.019 |
| oddsHQ | -0.019 |
| turn | -0.011 |
| runnerHand | +0.004 |
| deck:core-jinteki | -0.003 |
| rdUnrezzed | +0.003 |
| economyAssets | -0.001 |
| badPub | +0.000 |

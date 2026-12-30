# Learned evaluation fit

418447 positions from 27357 games · train 334351, holdout 84096 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.543 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.548 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.639 | 64.8 % |
| turns 5-8 | 21307 | 0.584 | 69.4 % |
| turns 9-12 | 19394 | 0.515 | 74.7 % |
| turns 13+ | 21553 | 0.450 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.251 |
| runnerPoints | -0.200 |
| runnerPointsToWin | +0.200 |
| points | +0.195 |
| pointsToWin | -0.195 |
| deck:core-weyland | +0.192 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.116 |
| hqIce | +0.113 |
| deck:core-anarch | -0.090 |
| agendasInHand | -0.088 |
| runnerCoverage | -0.087 |
| deck | +0.085 |
| runnerRig | -0.085 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.069 |
| remoteIce | +0.068 |
| oddsRD | -0.067 |
| runnerBreakers | -0.063 |
| deck:core-shaper | +0.062 |
| archivesAgendas | -0.062 |
| deck:core-hb | +0.059 |
| threatLoss | -0.059 |
| runnerCredits | -0.053 |
| remotes | -0.053 |
| hqUnrezzed | +0.043 |
| remoteUnrezzed | +0.042 |
| runnerTags | +0.040 |
| credits | +0.039 |
| unfunded | -0.035 |
| rezDebt | +0.033 |
| rdIce | +0.029 |
| deck:core-criminal | +0.027 |
| hand | +0.026 |
| oddsRemote | +0.019 |
| oddsHQ | -0.018 |
| turn | -0.013 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.003 |
| economyAssets | -0.002 |
| rdUnrezzed | +0.001 |
| badPub | +0.000 |

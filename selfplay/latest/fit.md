# Learned evaluation fit

418099 positions from 27357 games · train 333792, holdout 84307 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.649 | 72.2 % | 64.8 % |
| holdout | 0.549 | 0.649 | 71.8 % | 64.7 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21837 | 0.639 | 64.8 % |
| turns 5-8 | 21300 | 0.585 | 69.3 % |
| turns 9-12 | 19392 | 0.517 | 74.5 % |
| turns 13+ | 21778 | 0.451 | 78.7 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.254 |
| runnerPointsToWin | +0.203 |
| runnerPoints | -0.203 |
| deck:core-weyland | +0.194 |
| points | +0.191 |
| pointsToWin | -0.191 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.129 |
| hqIce | +0.112 |
| rdDensity | -0.110 |
| deck:core-anarch | -0.088 |
| agendasInHand | -0.088 |
| runnerCoverage | -0.084 |
| deck | +0.082 |
| runnerRig | -0.081 |
| creditLead | +0.069 |
| oddsRD | -0.068 |
| agendaPointsInHand | -0.067 |
| remoteIce | +0.066 |
| archivesAgendas | -0.066 |
| deck:core-hb | +0.064 |
| deck:core-shaper | +0.062 |
| runnerBreakers | -0.061 |
| threatLoss | -0.056 |
| runnerCredits | -0.052 |
| remotes | -0.051 |
| runnerTags | +0.042 |
| credits | +0.039 |
| hqUnrezzed | +0.038 |
| remoteUnrezzed | +0.037 |
| rezDebt | +0.036 |
| unfunded | -0.031 |
| rdIce | +0.030 |
| hand | +0.029 |
| deck:core-criminal | +0.025 |
| oddsHQ | -0.020 |
| oddsRemote | +0.019 |
| turn | -0.010 |
| deck:core-jinteki | -0.008 |
| economyAssets | -0.006 |
| runnerHand | +0.003 |
| rdUnrezzed | -0.003 |
| badPub | +0.000 |

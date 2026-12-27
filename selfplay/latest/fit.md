# Learned evaluation fit

417504 positions from 27307 games · train 333448, holdout 84056 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.542 | 0.650 | 72.1 % | 64.6 % |
| holdout | 0.550 | 0.648 | 71.6 % | 64.8 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21797 | 0.639 | 64.8 % |
| turns 5-8 | 21259 | 0.587 | 69.1 % |
| turns 9-12 | 19364 | 0.519 | 74.4 % |
| turns 13+ | 21636 | 0.454 | 78.5 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.430 |
| deck:core-nbn | -0.256 |
| runnerPoints | -0.200 |
| runnerPointsToWin | +0.200 |
| deck:core-weyland | +0.196 |
| points | +0.196 |
| pointsToWin | -0.196 |
| threatGain | +0.176 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.130 |
| rdDensity | -0.115 |
| hqIce | +0.112 |
| deck:core-anarch | -0.092 |
| agendasInHand | -0.090 |
| deck | +0.088 |
| runnerRig | -0.087 |
| runnerCoverage | -0.086 |
| agendaPointsInHand | -0.072 |
| creditLead | +0.069 |
| remoteIce | +0.067 |
| deck:core-shaper | +0.062 |
| runnerBreakers | -0.062 |
| oddsRD | -0.062 |
| deck:core-hb | +0.061 |
| archivesAgendas | -0.061 |
| threatLoss | -0.059 |
| runnerCredits | -0.053 |
| remotes | -0.047 |
| hqUnrezzed | +0.044 |
| runnerTags | +0.041 |
| credits | +0.039 |
| remoteUnrezzed | +0.038 |
| rezDebt | +0.037 |
| unfunded | -0.032 |
| hand | +0.029 |
| deck:core-criminal | +0.029 |
| rdIce | +0.026 |
| oddsRemote | +0.019 |
| oddsHQ | -0.018 |
| turn | -0.012 |
| deck:core-jinteki | -0.006 |
| rdUnrezzed | +0.003 |
| economyAssets | +0.002 |
| runnerHand | +0.000 |
| badPub | +0.000 |

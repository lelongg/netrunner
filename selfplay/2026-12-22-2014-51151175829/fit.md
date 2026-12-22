# Learned evaluation fit

418388 positions from 27357 games · train 334224, holdout 84164 (by game)

| set | log-loss | baseline log-loss | accuracy | corp win rate |
|---|---|---|---|---|
| train | 0.541 | 0.650 | 72.2 % | 64.6 % |
| holdout | 0.547 | 0.648 | 71.9 % | 65.0 % |

| holdout slice | n | log-loss | accuracy |
|---|---|---|---|
| turns 1-4 | 21842 | 0.638 | 64.9 % |
| turns 5-8 | 21305 | 0.584 | 69.5 % |
| turns 9-12 | 19392 | 0.516 | 74.6 % |
| turns 13+ | 21625 | 0.448 | 78.8 % |

Weights on standardized features (positive favours the Corp):

| feature | weight |
|---|---|
| staticValue | +0.427 |
| deck:core-nbn | -0.258 |
| runnerPoints | -0.202 |
| runnerPointsToWin | +0.202 |
| deck:core-weyland | +0.197 |
| points | +0.193 |
| pointsToWin | -0.193 |
| threatGain | +0.175 |
| remoteProgress | +0.132 |
| remoteAgendaPoints | +0.132 |
| hqIce | +0.113 |
| rdDensity | -0.110 |
| runnerCoverage | -0.088 |
| deck:core-anarch | -0.088 |
| agendasInHand | -0.088 |
| deck | +0.082 |
| runnerRig | -0.082 |
| remoteIce | +0.072 |
| oddsRD | -0.070 |
| agendaPointsInHand | -0.069 |
| creditLead | +0.067 |
| archivesAgendas | -0.063 |
| deck:core-shaper | +0.062 |
| deck:core-hb | +0.062 |
| runnerBreakers | -0.062 |
| threatLoss | -0.059 |
| remotes | -0.057 |
| runnerCredits | -0.053 |
| hqUnrezzed | +0.045 |
| remoteUnrezzed | +0.040 |
| runnerTags | +0.040 |
| credits | +0.037 |
| rezDebt | +0.034 |
| unfunded | -0.032 |
| hand | +0.028 |
| deck:core-criminal | +0.025 |
| rdIce | +0.024 |
| oddsRemote | +0.019 |
| oddsHQ | -0.017 |
| turn | -0.013 |
| deck:core-jinteki | -0.005 |
| runnerHand | +0.004 |
| rdUnrezzed | -0.001 |
| economyAssets | +0.001 |
| badPub | +0.000 |

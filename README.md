# Eval game replay viewer

**Open it:** https://connormcmk.github.io/eval-game-viewer/

Replays of recorded games from the eval game, a testbed for comparing ways a group can
govern shared resources.

A board has houses (the players) and assets. Each asset pays its owners while it runs and
spreads something over the map that helps or harms the houses it reaches. What each kind
of spread does to a house is hidden from the players and drawn fresh for each game; they
learn it from surveys. At each session the players decide, under some decision rule, which
assets run. A game is scored by its share captured: how much of the gap between the
starting arrangement and the best possible one the players closed.

## What you can look at

- **Runs.** Each run is a batch of games with a chart of results. Click a game to replay it.
- **Replay.** One game played back on the board, tick by tick. Sessions are marked on the
  timeline. Click an asset in the side panel to see its plume alone.
- **Agent card.** Click a house for that player's moves, votes, and (for model-played
  houses) its strategy notes and beliefs.
- **Costs.** What each run cost in model usage.

Three runs are included: one game with four houses played by language models, twenty
rule-based games comparing majority vote with owners-decide on ten boards, and ten games
with a rich absentee owner.

## What this is not

- **Not playable.** Games are played by agents in a separate engine and recorded. This
  site only plays the recordings back.
- **Baseline rules only.** The recorded games use majority vote and owners-decide. The
  mechanism this testbed was built to evaluate is not in these games yet.
- **A mock.** The pages are a working sketch built on real game logs, not a finished viewer.

## Reading the paint

Every asset has been running for a long time before a game starts, so its plume already
covers the ground it will ever cover. During a replay plumes do not spread or flow: when
an asset is switched off its plume fades where it lies, and when it is switched back on
it returns in the same place.

## About this repository

It is generated from the authors' working repository, so changes made here directly are
overwritten at the next release. Please open an issue instead of a pull request.

## License

MIT. See `LICENSE`.

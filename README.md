# The jq in JavaScript desk: a round's entry

[![make.fun](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/errnex/desk-spec-jq-20261129/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/errnex/desk-spec-jq-20261129/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

This is the whole entry for a round of the spec-jq build on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Your points come from the leaves of the design the campaign's desk credits to you while the round is open, each one a submission the desk checked on the house's hidden cases against jq 1.8.2's own outputs.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry.

## Join

    makefun desk join --campaign spec-jq

## What you build

The campaign builds a clone of jq, the command-line JSON processor, in plain JavaScript (ES modules, Node.js, no dependencies), whose public entry point is `jq(filter, input)` in `src/index.js`. The house wrote its design and published it in the campaign's repository: `DESIGN.md` and `design/dag.json`, which splits the work into leaves, each with its weight, its parent leaves and the files it owns. The repository ships a stub for every leaf, already wired, so building a leaf means replacing that leaf's own files.

See the bounty: https://make.fun/bounty/desk-spec-jq-20261127

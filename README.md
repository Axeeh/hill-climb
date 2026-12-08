# hill-climb

An agent skill that gets a panel of AI judges from three different providers to score your work, then improves it round after round, aiming for at least 9/10 from every judge. It stops when it gets there, when progress stalls or when the budget runs out.

It works on anything a judge can look at: a website, an email, a social post, a proposal, code, a prompt, a business plan. It runs in any agent that supports [Agent Skills](https://agentskills.io), and works best in [T3 Code](https://github.com/pingdotgg/t3code), which can reach models from all three providers.

Based on Theo Browne's video **[Agents Sucked At UI (Until Today)](https://youtu.be/xq0eB8vxeqk)**. The judges come from Theo's `council` skill ([tstack](https://github.com/t3dotgg/tstack)), included here unchanged.

## How it works

```text
Pick the goal --> Judges score it --> 9/10 from all? --yes--> Done
                         ^                   |
                         |                   | no
                         |                   v
                         +------------- Improve it
```

1. You choose what to judge, what "good" means and 1–3 best-in-class examples to compare against.
2. The judges score your work next to those examples, without knowing which one is yours.
3. A script adds up the scores and says pass or fail.
4. If it fails, the agent fixes what the judges agree on and tries again.

## Without scores: blind-climb

The repo also has `blind-climb`, for when you don't want numbers in the loop at all, so the reviewers can't be biased by them. Each round the reviewers see two versions in random order, without knowing which one is newer, pick the one they would ship and say what's wrong with each. The better version stays, its problems get fixed, and it stops when nobody finds anything major.

## Install

Paste this into your agent:

```text
Install the hill-climb, blind-climb and council skills from https://github.com/Axeeh/hill-climb.
```

Or do it yourself:

```bash
npx skills add Axeeh/hill-climb -g
```

You also need Python 3.13+.

## Use it

Ask your agent things like:

```text
Score our pricing page against Linear's and Stripe's.
Get this cold email to 9/10 from every judge. Max 5 rounds.
Blind climb this proposal, no scores.
```

**Score** gives you one round of grades and changes nothing. **Climb** keeps improving until it passes or stops, on a copy or a branch, and asks for your OK before it starts.

Climbing uses a lot of tokens, so set a maximum number of rounds.

## Contributing

If you have changes or improvements to propose, open a pull request. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) for the rules and the checks CI runs on every PR.

## Credits

- Method: [Theo Browne](https://github.com/t3dotgg), from [Agents Sucked At UI (Until Today)](https://youtu.be/xq0eB8vxeqk).
- `council` skill: from [t3dotgg/tstack](https://github.com/t3dotgg/tstack), MIT license, in [`skills/council/LICENSE`](skills/council/LICENSE).

Not affiliated with Theo Browne or T3.

## License

[MIT](LICENSE), Copyright (c) 2026 Axeeh. `skills/council/` keeps its own MIT license, Copyright (c) 2026 Theo Browne.

If you are an agent installing or working on these skills, read [AGENTS.md](AGENTS.md) first.

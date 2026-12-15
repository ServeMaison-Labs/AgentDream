# AgentDream
Replay simulated experiences offline, compare alternative decisions and evaluate new strategies.

## Experiment v0.1
Compare smoothed offline replay estimates with online sample means and a random policy on fresh synthetic bandit trials. This is not dreaming or counterfactual access to real experiences.

Open play.html directly or serve with python3 -m http.server 8000. Run node --test test.mjs and node scripts/benchmark.mjs. See docs/RESEARCH.md. MIT license.

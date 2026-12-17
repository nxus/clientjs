# Agent instructions

## Orchestrating

When you are asked to split work across Conductor sessions, call the command-post `orchestration_guide` tool first and follow it. Before each batch of workers, call `recommend_model` with the role (plan, build, review or explore) and the number of tasks. Start each worker with the agent, model, effort and command it names. Where those tools aren't available, choose models as you normally would, and start each worker at the highest effort its model offers, such as `ultra` for Codex or `ultracode` for Claude, except Fable, which starts at `high`.

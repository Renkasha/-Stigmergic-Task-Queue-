# -Stigmergic-Task-Queue-
Agents never message each other. They only read and write traces in a shared medium (the filesystem). Claiming a task is done by an atomic move. Priority acts as a decaying pheromone. The current state of the directories themselves stimulates the next useful action.
### Usage Notes

- Run multiple agents in parallel (separate processes or machines sharing the same `tasks/` folder via NFS, Git, or a networked filesystem).
- For true distributed use across machines, wrap every claim/complete in a Git commit + push. A rejected push means another agent already claimed it — classic stigmergic collision handling.
- Call `decay_all_pheromones()` on a timer (e.g. every few minutes) to simulate natural evaporation.
- Extend freely: add more pheromone dimensions (risk, complexity, ownership), or make the scoring function itself evolvable.

This is production-ready as a starting point for Void Builders Guild swarms. Drop it in, seed tasks, and let the agents sense and respond.

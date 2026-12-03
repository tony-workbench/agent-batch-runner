# agent-batch-runner

A small harness that runs the Claude Agent SDK unattended over a table of tasks and produces one self-contained HTML learning page per task. Each task runs in its own process; the agent reads a few Markdown documents (rules, style guide, review checklist), writes the page with subagents, has it reviewed, and delivers it with a recorded hash.

## What you need

- Python 3.10 or newer
- An Anthropic API key in `ANTHROPIC_API_KEY` (only for real runs; the tests make no API calls)

## Steps

1. Get the code:

   ```sh
   git clone https://github.com/tony-workbench/agent-batch-runner.git
   cd agent-batch-runner
   ```

2. Create a virtual environment and install the dependencies:

   ```sh
   python3 -m venv .venv
   .venv/bin/pip install -r requirements.txt
   ```

3. Run the tests:

   ```sh
   .venv/bin/python -m pytest -q
   ```

4. Copy the example config and task table:

   ```sh
   cp config.example.json config.json
   cp templates/tasks.example.json tasks.json
   ```

5. Put your source material where each task's `evidence` points, and edit the three documents in `templates/` to describe your rules.

6. Export your key and run one task first:

   ```sh
   export ANTHROPIC_API_KEY=...
   MAX_TASKS=1 bin/start
   ```

   Without `MAX_TASKS`, `bin/start` works through the whole table.

7. To stop cleanly at any time, run `touch .state/STOP`. Running tasks finish, then the wrap-up writes `summary.md` in a `reports` folder next to the output folder (`output_dir` in the config, `output` by default).

## Docs

- [docs/harness.md](docs/harness.md): how the harness is built (processes, guard, subagents, timeouts)
- [docs/workflow.md](docs/workflow.md): what happens to one task, from claim to delivery
- [docs/documents-the-agent-reads.md](docs/documents-the-agent-reads.md): the Markdown files and the task table the agent reads, and how to write them

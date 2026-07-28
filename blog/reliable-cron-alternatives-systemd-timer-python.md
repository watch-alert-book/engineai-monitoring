# Reliable Cron Alternatives: systemd Timers for Python Scripts

Cron is fine until you need to know *why* a run didn't happen. No built-in
logging of missed runs, no dependency ordering, no easy way to catch up
after the machine was asleep or rebooted. For a script that has to run
every hour, unattended, for months, that gap matters.

## Start with the simplest thing that works

For a single-purpose polling script, cron is still a reasonable starting
point. This project's check command is designed to run once and exit,
which is exactly what cron (or any scheduler) expects:

```bash
crontab -e
# Call the venv's python binary directly, no "source activate":
0 * * * * cd /path/to/engineai-monitoring && .venv/bin/python EngineAI_IPO_Starter.py --check >> logs/cron.log 2>&1
```

The `--check` flag matters more than it looks: it's what makes the script
scheduler-agnostic in the first place. From the CLI definition in
[`EngineAI_IPO_Starter.py`](../EngineAI_IPO_Starter.py):

```python
parser.add_argument(
    "--check", action="store_true",
    help="Einen einzelnen Check-Durchlauf ausführen und beenden "
         "(so wird das Skript in Cron/systemd aufgerufen, Kapitel 12).",
)
```

A script built as "run once, exit cleanly" can be driven by cron, a systemd
timer, or a container orchestrator's job scheduler without any code changes
— the scheduling mechanism is a deployment decision, not an application
concern.

## Where cron falls short

Two cron limitations show up quickly once a monitoring script has been
running for a few weeks:

- **Silent misses.** If the machine is down at `:00`, that run just never
  happens — nothing logs it, nothing retries it, nothing tells you.
- **No structured logs.** You're stuck redirecting to a flat file
  (`>> logs/cron.log 2>&1`) and grepping it yourself.

## What a systemd timer adds

A systemd timer unit pairs with a service unit and gets you, for free:

- `Persistent=true` — if the machine was off when the timer should have
  fired, it runs once on next boot instead of silently skipping.
- `journalctl -u engineai-monitor.service` for structured, timestamped logs
  with no custom redirection.
- `systemctl list-timers` to see next/last run times for every scheduled
  job on the box at a glance.
- Dependency ordering (`After=network-online.target`) so the script doesn't
  fire before the network is actually up — a real failure mode for RSS
  polling on boot.

The tradeoff is two unit files instead of one crontab line, and slightly
more ceremony to change the schedule. For a script that emails or messages
you when something important happens, that ceremony buys real reliability.

## Picking one

If you're prototyping or the job isn't critical, cron's one-liner is the
right call — don't reach for systemd timers on day one. Once the script is
something you depend on (alerts you can't afford to miss), the migration to
a systemd timer is small and the reliability gain is not.

The book **Watch & Alert** walks through both setups end-to-end — the cron
one-liner, the full systemd timer + service unit pair, and the Docker
alternative — including the failure modes each one does and doesn't cover,
in Chapter 12. Full guide: [watch-and-alert.de](https://watch-and-alert.de).

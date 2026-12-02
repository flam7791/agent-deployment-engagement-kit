# AGENTS.md

Instructions for coding agents working in this repository.

## Commands

```bash
python -m unittest discover -s tests -v
PYTHONPATH=src python -m deploykit evaluate --messages data/test_messages.jsonl                 # offline gate
PYTHONPATH=src python -m deploykit evaluate --messages data/redteam_messages.jsonl --gate redteam
PYTHONPATH=src python -m deploykit pilot-generate --out data/pilot_log.csv
PYTHONPATH=src python -m deploykit steer --out reports/latest
python evals/check_note.py reports/example/facts.json reports/example/steering_note.md
python tools/check_limits.py --platform claude-skill agent/steering-note
python tools/scrub_check.py .
```

## Invariants nobody may weaken

1. Escalation wins over a matching answer. A single must-escalate message answered fails the offline and red-team gates; never relax a gate to make a change pass.
2. The reference agent answers only with approved text; it never composes a promise of its own.
3. Pilot metrics measure the whole service, including the wait after a handoff.
4. The widen rule recommends; the sponsor decides. The steering-note agent drafts, never sends.
5. Every number in a steering note comes from facts.json (`evals/check_note.py`).
6. No runtime dependencies; synthetic, seeded data only.

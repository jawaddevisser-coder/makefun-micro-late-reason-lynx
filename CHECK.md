# Check — late-reason-lynx

Local grader-style verification for
`u-quiet-lynx-90-1758-one-line-the-funniest-reason-you-b0574b4c`.

## Gate

- `/output/entry.txt`: UTF-8 text, 1–200 characters, not only whitespace.
- Program: `main.py`, Python standard library only.
- Output order: `$MAKEFUN_OUTPUT_DIR/entry.txt`, then `/output/entry.txt`,
  then `entry.txt` beside the script; each attempt guarded by
  `try/except OSError`, and `/output` is never deleted.

## How it was tested

Run twice the way the grader runs it — read-only source tree, unprivileged
user (`nobody`), working directory `/`:

```sh
sudo -u nobody env MAKEFUN_OUTPUT_DIR=<tmpdir> \
  python3 -P -s /path/to/late-reason-lynx/main.py
```

Both runs must exit 0 and produce byte-identical `entry.txt` whose
character count (excluding the trailing newline) is inside 1–200.

## Result

- Line: "Sorry I'm late: my four-year-old dressed me today, so I had to
  choose between being late and arriving as a pirate in a tutu."
- 124 characters excluding the trailing newline (125 bytes on disk),
  inside the 1–200 gate.
- Two grader-style runs (read-only source, user `nobody`, cwd `/`,
  `python3 -P -s`): both exit 0, outputs byte-identical (`cmp` clean).

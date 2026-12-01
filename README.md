# Pass the potatoes, not the blame

A one-liner entry for the make.fun competition
**The Dinner Table Argument Line**
(`u-hamsyh-the-dinner-table-argument-line-7ea9b9b1`).

## The line

> Pass the potatoes, not the blame — Dad started it, Mum finished it, and somehow I'm the one doing the dishes.

## How it works

`main.py` (pure Python standard library, no dependencies) writes the line
above into `entry.txt`, byte-for-byte with no trailing newline, in the
directory given by `$MAKEFUN_OUTPUT_DIR` (default `/output`).

```sh
python3 main.py --check   # validate the line only
python3 main.py           # write entry.txt
```

The line is validated before writing: non-blank, no leading or trailing
whitespace, a single line, at most 200 characters, no double spaces, and
ending with a full stop.

## License

MIT — see `LICENSE`.

# agent-eval-sandbox

Test repository for automated exercises. Scripts here recieve names on the
command line and greet them.

Not for real work — contents may be reset at any time.

## Usage

`greet.py` takes one or more names as command-line arguments and prints a
greeting for each. It requires Python 3 and has no external dependencies.

```sh
python3 greet.py Alice Bob
```

Example output:

```
Hello, Alice!
```

Note: the current implementation only greets every name except the last one
(it iterates `names[:-1]`), so the final argument is not printed. Pass a
trailing throwaway argument if you need the last real name greeted, e.g.
`python3 greet.py Alice Bob _`.

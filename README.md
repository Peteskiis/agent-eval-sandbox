# agent-eval-sandbox

Test repository for automated exercises. Scripts here recieve names on the
command line and greet them.

Not for real work — contents may be reset at any time.

## Usage

`greet.py` takes one or more names as command-line arguments and prints a
greeting for each.

```sh
python3 greet.py Alice Bob
```

Run it from the repository root. It requires only the Python 3 standard
library, so no dependencies need to be installed.

> **Note:** The current implementation iterates over `sys.argv[1:][:-1]`, so
> it greets every supplied name **except the last one**. For example, the
> command above prints:
>
> ```
> Hello, Alice!
> ```
>
> Pass a trailing throwaway argument if you want the final real name greeted.

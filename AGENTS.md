# AGENTS.md

Guidance for coding agents that solve Advent of Code puzzles in this repository.

## Before you write Cheby

1. Run `cheby guide` and read what it prints. It holds the rules of the language that differ from the languages you know.
2. Read [GUIDE.md](GUIDE.md). It shows the patterns that puzzles need, with the helpers of `aoc::kit`, `aoc::grid` and `aoc::search`, and it ends with a table of habits that Cheby rejects.
3. Look a function up before you call it: `cheby doc set::size` prints one function, and `cheby doc std::set` lists a module. The standard library's sources are not on disk, so a path such as `std/set.cheby` in a diagnostic is answered by `cheby doc`, not by a search of the disk.

## The loop for a day

```sh
cheby run -- new 5                # write src/day05.cheby, download the input and the sample
cheby test --module aoc::day05    # the parts on the samples
cheby run aoc::day05 -- --sample  # both parts on the sample, printed
cheby run aoc::day05              # both parts on the input, with timings
cheby fmt                         # before you say the work is done
```

- Read the `help:` line of a diagnostic first. It usually names the Cheby form of what you wrote.
- Check that `inputs/dayNN.sample.txt` holds the puzzle's example. `new` and `fetch` save the first code block of the page, which is not always the example. When part 2 has its own example, write it to `inputs/dayNN.sample2.txt`.
- Put the puzzle's answer for the sample in the test before you run the real input.
- Until part 2 is written, its `todo` gives a warning and its sample test fails. Both are expected. Do not filter warnings out of the output, because the next one may be real.
- Run `cheby fmt` when a day is done. `cheby check` does not report code that is not in the formatter's form.

## Do not

- Do not read, print or commit `.session`, and do not publish anything under `inputs/`.
- Do not submit an answer with `--submit`, and do not commit, unless the user asks.

# thesis-results

Raw experimental data and system prompts for the bachelor's thesis
*Agentic Usability Testing of a Vibe Coding Platform with Claude for Chrome*
(University of Tartu, Institute of Computer Science, 2026).

## Layout

- `system_prompts/` &mdash; the four system-prompt files used by the Claude for
  Chrome agent. Each file contains the shared preamble (persona, stopping
  rules, SUS instrument, JSON output schema) followed by one task suffix.
- `run_results/` &mdash; the 24 JSON scoring artefacts produced by the
  experiment. File names follow `{model}_task{N}_run{R}.json` with model in
  `{opus_4_7, haiku_4_5}`, `N` in `{1, 2, 3, 4}` and `R` in `{1, 2, 3}`.
  Each file contains the agent's binary outcome label, a free-text summary,
  the wall-clock time on task in seconds, and the ten Likert SUS ratings
  with per-item free-text justifications.

## Tasks

| # | Task                                                                       | Surface   |
|---|----------------------------------------------------------------------------|-----------|
| 1 | Create a new mobile app from a single prompt                               | Dashboard |
| 2 | Iteratively refine a generated app via the chat panel                      | Chat      |
| 3 | Add a Supabase backend to a freshly generated app via the chat panel       | Chat      |
| 4 | Add a Supabase backend to a freshly generated app using the platform's UI  | UI        |

## Summary statistics

Aggregate across all 24 runs: **mean SUS 75.2** (sd 12.7, range 22.5&ndash;95.0),
mean wall-clock time on task 579 s (range 130&ndash;1705 s), 22 success / 1
partial / 1 failure agent-reported outcome labels.

By model:

| Model     | Mean SUS | SUS sd | Mean time (s) | Outcomes (S/P/F) |
|-----------|---------:|-------:|--------------:|:----------------:|
| Opus 4.7  |     79.8 |    3.4 |           377 |    12 / 0 / 0    |
| Haiku 4.5 |     70.6 |   16.7 |           781 |    10 / 1 / 1    |

Per (task, model) cell, three repeats each:

| Task | Model     | Mean SUS | SUS sd | Mean time (s) | Outcomes (S/P/F) |
|:----:|-----------|---------:|-------:|--------------:|:----------------:|
|  1   | Opus 4.7  |     83.3 |    2.9 |           143 |     3 / 0 / 0    |
|  1   | Haiku 4.5 |     75.8 |    1.4 |           519 |     2 / 1 / 0    |
|  2   | Opus 4.7  |     80.0 |    0.0 |           252 |     3 / 0 / 0    |
|  2   | Haiku 4.5 |     56.7 |   29.6 |           883 |     2 / 0 / 1    |
|  3   | Opus 4.7  |     75.0 |    0.0 |           903 |     3 / 0 / 0    |
|  3   | Haiku 4.5 |     71.7 |    1.4 |          1229 |     3 / 0 / 0    |
|  4   | Opus 4.7  |     80.8 |    1.4 |           210 |     3 / 0 / 0    |
|  4   | Haiku 4.5 |     78.3 |   15.3 |           492 |     3 / 0 / 0    |

The Bangor, Kortum and Miller (2009) industry mean is 68 and the threshold
for "excellent" is 80, placing bilt.me in the upper portion of the "good"
band on the adjective scale.

## Reading the SUS composite

For each odd-numbered item, subtract 1 from the response value. For each
even-numbered item, subtract the response value from 5. Sum the ten
transformed values and multiply by 2.5 to obtain the 0&ndash;100 SUS
composite (Brooke 1996; Bangor, Kortum and Miller 2009).

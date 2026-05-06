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

## Reading the SUS composite

For each odd-numbered item, subtract 1 from the response value. For each
even-numbered item, subtract the response value from 5. Sum the ten
transformed values and multiply by 2.5 to obtain the 0&ndash;100 SUS
composite (Brooke 1996; Bangor, Kortum and Miller 2009).

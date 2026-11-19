Open-ended autonomous materials exploration

Data and research records from four AI-agent materials exploration campaigns
using AkaiKKR first-principles calculations.

CONTENTS
result_summary/
  analysis_candidates.csv  Consolidated results: 1,200 candidates, 300 per condition.
  DATA_DICTIONARY.txt       Column definitions and units.
campaigns/
  gpt_autonomous/           GPT autonomous exploration (CSV label: GPT_closed).
  claude_autonomous/        Claude autonomous exploration (CSV label: Claude_closed).
  gpt_batch/               GPT batch exploration (CSV label: GPT_oneshot).
  claude_batch/            Claude batch exploration (CSV label: Claude_oneshot).

Each campaign contains its specification, summary tables, candidate metadata
and results, exploration records, and selected calculation inputs. In autonomous
exploration, previous results inform subsequent proposals. In batch exploration,
the 300 candidates are fixed before calculation; the frozen candidate lists
and associated records are included.

The consolidated table also includes original proposal rationales, hypotheses,
interpretations, notes and literature records. Multiple evidence and reference
records are stored as JSON arrays; see DATA_DICTIONARY.txt for details.


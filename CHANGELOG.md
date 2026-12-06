# Changelog

## 0.1.0

- `humanize` and `humanize_between` say how far away a span is in Egyptian Arabic, with the
  dual, the plural for three to ten, the singular again above eleven, and the words for
  yesterday, tomorrow and now.
- `parse_relative` reads those phrases back, with Arabic-Indic digits or number words, and
  refuses text with no relative time or with two directions.
- `plural` gives the unit word on its own.
- `month_name` and `weekday_name` for the Egyptian calendar names, week starting on Saturday.
- A command line for all of it.

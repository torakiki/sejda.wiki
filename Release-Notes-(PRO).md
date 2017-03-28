# Release Notes (PRO)

There are the release notes for Sejda PRO. Looking for [Sejda OSS release notes](github.com/torakiki/sejda/releases/)?

# 3.0.3

- Added font support for Telugu and Bengali languages
- Form fields related bugfixes

# 3.0.0

- Tasks moved from OSS:
  + compress 
  + crop
  + convert to grayscale
  + extract text
  + split down the middle
  + split by text
  + n-up
  + repair

- Improvements to underlying low level PDF parsing engine, SAMBox.
- Support for single file output for tasks that also work in batch mode (`FileOrDirectoryTaskOutput`).
- 'Rename' existing output policy, that renames output files that already exist
default sejda.xml configuration file provided
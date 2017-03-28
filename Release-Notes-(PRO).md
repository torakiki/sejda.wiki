There are the release notes for Sejda PRO. Looking for [Sejda OSS release notes](https://github.com/torakiki/sejda/releases/)?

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

- Improvements to underlying low level PDF parsing engine, _SAMBox_.
- Support for single file output for tasks that also work in batch mode (`FileOrDirectoryTaskOutput`).
- _Rename_ existing output policy, that renames output files that already exist
- default _sejda.xml configuration_ file provided out of the box
- _Compress_ task 
  + gets a new option to convert all images to grayscale.
  + handles image softmasks correctly
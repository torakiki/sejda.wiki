These are the release notes for Sejda SDK Pro. Do you want to know what's going on with the open source [Sejda SDK](https://github.com/torakiki/sejda/commits/master)?

# 3.2.29
- SplitDownTheMiddle task: adjust annotations rectangle
- Upgraded Sejda SDK

# 3.2.26
- Crop task: fixed crash in case of batch input
- Upgraded Sejda SDK

# 3.2.24.1
- Crop task: fixed incorrect calculation in case of rotated and already cropped files

# 3.2.24
- Grayscale convert task: fixed incorrect handling of uncoloured tiling pattern
- Upgraded Sejda SDK

# 3.2.22
- OptimizeTask: improved form xobjects unused resources detection
- Upgraded Sejda SDK

# 3.2.19
- Upgraded Sejda SDK

# 3.2.17
- OptimizeTask: improved form xobjects optimization

# 3.2.14
- Adds support for color and italics when replacing text

# 3.2.13
- Upgraded Sejda SDK

# 3.2.12.2
- Extract by text should fail if it extracts only some blanks

# 3.2.12.1
- Better file existence check

# 3.2.11
- OptimizeTask: better handling of cases where the compression did not have the desired effect

# 3.2.8
- Upgraded Sejda SDK

# 3.2.3
- Upgraded Sejda SDK

# 3.2.1
- Avoid OoutOfMemory when compressing files with very large images

# 3.1.3
- Redact engine avoid crash in case no match is found

# 3.1.2
- Upgraded Sejda SDK

# 3.1.1
- Upgraded Sejda SDK

# 3.1.0.3
- Grayscale convert task: Don't convert white to black, even when used in text

# 3.1.0.2
- Grayscale convert task: should be able to skip images and only grayscale text
- Grayscale convert task: for offset printing scenario, convert text to all black instead of grayscale

# 3.1.0.1
- Allow replacement text to be at a different location than redacted

# 3.1
- Enabled console validation
- Upgraded Sejda SDK

# 3.0.18
- Upgraded Sejda SDK

# 3.0.17
- Upgraded Sejda SDK

# 3.0.16
- Upgraded Sejda SDK

# 3.0.15
- Upgraded Sejda SDK

# 3.0.14
- Crop bugfix java.lang.IllegalStateException
- Upgraded Sejda SDK

# 3.0.13.1
- Handling of transparency groups

# 3.0.13
- Upgraded Sejda SDK

# 3.0.12
- Upgraded Sejda SDK

# 3.0.11
- Upgraded Sejda SDK

# 3.0.10
- Upgraded Sejda SDK

# 3.0.9
- Upgraded Sejda SDK

# 3.0.8
- Upgraded Sejda SDK

# 3.0.7
- Upgraded Sejda SDK

# 3.0.6
- Upgraded Sejda SDK

# 3.0.5
- Upgraded Sejda SDK

# 3.0.4
- Upgraded Sejda SDK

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
# OctoEdit: bug reports and feature requests

OctoEdit is a modular text and code editor for Windows and macOS: a small, fast core where almost every feature is a plugin.

- Website and downloads: https://octoedit.com
- Documentation: https://docs.octoedit.com

This repository is the public issue tracker of OctoEdit. It holds no source code.

## Reporting a bug

1. Look through the [open issues](https://github.com/octoedit/octoedit/issues) first; the problem may already be known.
2. Open a new issue with the **Bug report** form.
3. Name the version shown in **About OctoEdit**, your operating system, what happened and, if you can, the steps to reproduce it.

No GitHub account? Use the form at https://octoedit.com/report-a-bug instead.

### The diagnostics log

OctoEdit keeps a diagnostics log that often shows what went wrong:

- Windows: `%LOCALAPPDATA%\7-bits\OctoEdit\Diagnostics\log\mte.log`
- macOS: `~/Library/Application Support/7-bits/OctoEdit/Diagnostics/log/`

Paste the lines from around the time of the problem into the report. Issues are public, so look the lines over first and remove anything you would rather not share, such as file names.

## Suggesting a feature

Open a new issue with the **Feature request** form and describe what you are trying to do. Ideas for new plugins can also be sent through https://octoedit.com/suggest-a-plugin.

## Writing plugins

Sample plugins and starter templates, in C++ and in Python, are in [octoedit/plugin-samples](https://github.com/octoedit/plugin-samples). The Plugin SDK itself ships inside every OctoEdit package, and the plugin documentation is at https://docs.octoedit.com/develop/writing-a-plugin/.

## Security problems

Please do not report a security problem in a public issue. Write to hello@octoedit.com instead.

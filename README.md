# powershell

A single Windows PowerShell script, `powershelltrial.ps1`, that keeps a Python
scraping job running by restarting it when no Python process is present.

## What it does

The script loops forever. Every iteration it:

1. Sleeps 20 seconds (`sleep -s 20`).
2. Looks for a running `python` process with `Get-Process -Name python`.
3. If none is found, checks whether `chromium` is running. If it is, the script
   stops it (`Stop-Process -Name chromium | Wait-Process -Name chromium`) and
   then runs the scraper.
4. Changes directory to
   `C:\Users\User\PycharmProjects\keysurveyscrape\Key Survey Webscrape` and
   invokes `python processing.py`.

The path to `processing.py` is hard-coded and must exist on the machine for the
script to work. The loop has no exit condition; stop it with Ctrl+C.

## Layout

- `powershelltrial.ps1` - the entire program.
- `.gitattributes` - text normalization rules and Visual Studio/C# diff settings.
- `.gitignore` - Windows-specific ignores such as `Thumbs.db`, `Desktop.ini`,
  `$RECYCLE.BIN/` and installer files.

## Requirements

- Windows with Windows PowerShell (`Get-Process`, `Stop-Process`, `sleep`).
- A Python installation on `PATH`.
- The scraper checked out at the hard-coded path above.

## Build / Run

There is no build step. Run the script from a PowerShell prompt:

```
.\powershelltrial.ps1
```

## Status / Notes

- No license file is present.
- The absolute path and process names make the script specific to one machine
  and one project; edit `powershelltrial.ps1` before using it elsewhere.

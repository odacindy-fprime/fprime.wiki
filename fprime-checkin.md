# References
  * https://github.com/nasa/fprime/blob/devel/CONTRIBUTING.md
  * https://github.jpl.nasa.gov/FPRIME/fprime-open-source-review/wiki/So-You-Want-To-Work-on-F%C2%B4:-A-Simple-On%E2%80%90Boarding-Guide
  * https://github.jpl.nasa.gov/FPRIME/fprime-open-source-review/wiki/F'-Platform-CI---Reusable-FIT-CI-Setup-Guide#overview
  * https://github.com/nasa/fpp/wiki/Adding-New-Features-to-FPP#f-prime-integration

# Example pull-request
https://github.com/nasa/fprime/pull/4586

# How to format before checking in
* Go to your fprime directory (e.g., cd /Users/coda/fprime-crc-prmDb-LOCAL-dev3/fprime)

* How to run the code formatter from Michael Starch https://jpl.slack.com/archives/D0A1RAQPEF2/p1766190207174899
```
cd Svc/PrmDb
fprime-util format -d .
git add -u .
git commit -m "issue-???? message...."
git push

* Another way to format from Thomas Boyer-Chammard
git diff --name-only devel...HEAD | fprime-util format --stdin
```

[Look here for "then do a pull request"](https://github.com/odacindy-fprime/fprime/wiki/Cindy-Notes-for-CRC-PrmDB-Unit--Test)

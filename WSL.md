## WSL3 Performance is about 5-60% faster than WSL2 depending on the workload

- https://tonym.us/wsl2-vs-wsl3-benchmarks.html
- https://news.ycombinator.com/item?id=49998801

## WSL Keeps Getting Better

- https://www.xda-developers.com/wsl-keeps-getting-better-and-its-because-microsoft-is-finally-admitting-where-developers-want-to-be/
- https://news.ycombinator.com/item?id=48796037

## Getting Windows compiled executeables for to be detected as safe to use by Defender

1. I login to Win11 using my outlook.com account.
2. I have all those Win11 telemetry features enabled.
3. I compile executeables.
4. I upload executeables to downloads of my FOSS project at GitHub, in this case https://secretchronicles.org
5. I download executeable from FOSS project website.
6. I run executeable. When Defender asks about running it, I submit it to Microsoft, being owner of executeable, giving details from what URL it was downloaded, and that it's safe to run.
7. I repeat above all steps for all executeables I have compiled. So those executeables become known, that I have developed and compiled them.

Source: https://github.com/jart from Discord, about executeables of https://redbean.dev

## Fix for .bashrc not executing on startup in Ubuntu on Windows Subsystem for Linux

1. Install WSL https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps
2. Install Ubuntu 24.04 from Microsoft Store
3. At Ubuntu, type: `rm ~/.bash_profile`
4. At PowerShell as Administrator, type: `wsl.exe --shutdown`
5. Now .bashrc works at Ubuntu.

Source: https://www.cloudwithchris.com/blog/fix-bashrc-not-executing-wsl/

## Microsoft Rolling Out New Windows Subsystem For Linux "WSL" Features For 2024

https://www.phoronix.com/news/Microsoft-WSL2-2024-Features

https://devblogs.microsoft.com/commandline/whats-new-in-the-windows-subsystem-for-linux-in-may-2024/

https://news.ycombinator.com/item?id=40529217

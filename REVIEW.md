# MirrorX PC Optimizer · v2.0 technical review

**Scope** Static comparison of [v1 at 8036b6b](https://github.com/mirrorx07-git/MirrorX-Pc-Optimizer-v.1.0/tree/8036b6b), including the batch file inside its archive, with the [supplied v2 source](MirrorX%20PC%20Optimizer%20v2.0.bat). Neither optimizer was executed. Line numbers refer to the original v2 file.

## From v1 to v2

V1 ships a ZIP, a public password note, an MIT license and a README. Its actual archive contains `MirrorX Pc Optimizer v.1.0.bat`. The README refers to `MirrorX_Optimizer.bat`, which is absent from that tree. V2 links directly to its real files and includes a readable source copy.

V1 routes menu choices to separate labels. Quick mode and report mode both disable hibernation and empty the system drive's Recycle Bin. Only report mode writes `MirrorX_Report.txt`. V2 retains those operations, makes reporting automatic, and removes the choice of which actions to perform. The v1 roadmap items for browser caches and Windows event logs appear in v2. Backup and custom profiles remain absent.

## Findings to address before general use

| Priority | Source | Finding and consequence | Suggested change for a future version |
|---|---|---|---|
| High | 97–175, 373–389 | Recursive deletion trusts environment paths. The drive-wide temporary file search can reach working files outside normal cache locations. Zoom and Spotify targets include data folders. | Validate resolved paths, limit deletion to documented cache locations and preview candidates. |
| High | 219–238 | The event-log loop attempts to clear every channel without exporting records. CBS logs and crash artifacts are also targeted. This can remove evidence needed for support or incident review. | Preserve diagnostics by default and remove event-log clearing from routine cleanup. |
| High | 261–329 | Interruption between service stop and start can leave services stopped. Previously stopped services can be started. Network changes can disrupt a remote session. | Record initial states, restore them on failure and make network resets a separate choice. |
| High | 390–418 | Disk Cleanup profile 100 may already contain other selections. The explicit Recycle Bin directory removal can affect multiple users. | Avoid reusing an existing profile. Require separate confirmation and limit scope to the current user. |
| Medium | 239–260 | Matching a LocalAppData folder name against Program Files does not establish uninstall status. The counter increments after an ampersand independently of successful removal. | Skip uncertain matches and count only verified removals. |
| Medium | 330–353 | Changing a minimum working set does not measure memory reclaimed. Garbage collection runs inside a short-lived PowerShell process. | Remove system-wide memory claims and report measured results only. |
| Medium | 354–372 | Microsoft’s standard PnpDevice module does not list `Restart-PnpDevice`. Both display methods run unconditionally and errors are hidden. | Make display recovery optional and report unsupported methods honestly. |
| Medium | 419–end | The English free-space parser can fail on localized systems. The success banner and zero exit code do not reflect individual failures. | Read numeric free space, record per-command results, and distinguish skipped, failed and completed steps. |

## Validation plan for a future build

Use a disposable VM without shared folders. Restore a clean snapshot between cases. Keep observations outside the guest because its event logs may be cleared.

- [ ] Compare original and extracted batch hashes before testing.
- [ ] Verify that declining elevation leaves the system unchanged.
- [ ] Record service states, network configuration, power settings and Disk Cleanup profile 100 before and after a run.
- [ ] Place harmless test files in a temp directory, a separate project directory and the Recycle Bin. Record exactly which survive.
- [ ] Compare the log with independent observations when a file is locked or a command is unavailable.
- [ ] Test a non-English Windows installation and a redirected Desktop. Compare reported disk space with the actual free-space change.
- [ ] Review the log for identifying details before sharing any test output.

## Command references

Microsoft documents [event log enumeration and clearing](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil), [Disk Cleanup profiles](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cleanmgr), the [TCP/IP reset procedure](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/reset-tcp-ip-net-shell) and [available PnpDevice commands](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/?view=windowsserver2025-ps).

[Return to the README](README.md)

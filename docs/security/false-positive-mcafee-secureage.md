# McAfee and SecureAge false positive

This document is meant to request reclassification of MoliOptimizer at McAfee and SecureAge. It is not a procedure to bypass antivirus software: the two engines must analyze the file and update their signatures or allowlist.

## Application details

- Product: MoliOptimizer v5.2 (web) and MoliOptimizerFast v5.2 (classic)
- Author: Molinays
- Version: 5.2.0
- Repository: https://github.com/Molinays/MoliOptimizer
- Releases: https://github.com/Molinays/MoliOptimizer/releases
- Type: Windows optimizer with a web GUI and a classic GUI
- Engine: PowerShell 5.1, with a C# WebView2 shell in the web edition
- Signing: the current build has no trusted code-signing certificate available; submit the exact unsigned release artifact and its hash

## Files and hashes

Use the hashes from the exact build you submit, not older ones. They are published next to the binaries in `dist/v5.2/SHA256SUMS.txt`:

```powershell
Get-FileHash .\MoliOptimizer.exe -Algorithm SHA256
Get-FileHash .\classic\MoliOptimizerFast-IT.exe -Algorithm SHA256
Get-FileHash .\classic\MoliOptimizerFast-EN.exe -Algorithm SHA256
```

Signing changes every hash, so always take the values from the exact artifact you upload.

## Declared behavior

MoliOptimizer:

- scans hardware, disks, apps, services and startup entries;
- applies only the optimizations the user selected and confirmed;
- saves a backup in `%ProgramData%\MoliOptimizer` and offers a restore;
- uses PowerShell for system operations and requires elevation for registry, services, Appx and power settings;
- in the web edition serves the GUI to WebView2 through intercepted resources, without opening a local HTTP server;
- the release embeds a standard compressed ZIP payload for the web UI and an LZNT1-compressed script for the Fast builds; the transparent variant for analysis is built with `Build-All.ps1 -Transparent`; it does not use `ps2exe` and is not an evasion packer;
- does not install persistent services, does not create drivers and does not open command-and-control connections;
- contacts GitHub only for the update check and uses official links for winget and ISO downloads.

RAM optimization (the Gaming and Deep clean profiles) and the other optimizations are user-requested features documented in the README.

## McAfee

Official detection dispute form:

https://www.mcafee.com/en-us/consumer-support/dispute-detection-allowlisting.html

Procedure:

1. Open **Dispute a Detection & Allowlisting Data**.
2. Fill in name, email, company and description.
3. Attach the release file (signed, when available), or a ZIP containing it.
4. Quote the exact detection name shown by VirusTotal/McAfee.
5. Include the VirusTotal report link and the SHA-256 hash.
6. Explain that MoliOptimizer is a Windows optimizer published by Molinays and that the behavior is described above; a trusted signature is the next release step.
7. Submit and keep the request reference.

McAfee quotes about two business days, but a reply can take longer. The form requires you to be authorized to submit the software.

If the form is unavailable, the historical McAfee Labs channel is `virus_research@avertlabs.com`; for a false positive the form is preferred. For email submission the ZIP must use the password `infected`.

## SecureAge

Official form:

https://www.secureage.com/support/report-false-positive

Procedure:

1. Compress the file into a **ZIP**, not 7zip or RAR.
2. Protect the ZIP with the password `infected`.
3. Upload the file from the form.
4. Provide the version, SHA-256 hash, detection name and application description.
5. State accurately whether the submitted file has a trusted signature; do not describe an unsigned file as signed.
6. Submit and keep the confirmation.

SecureAge analyzes the file and can forward the reclassification to the engines that detect it.

## Microsoft Defender

If Defender keeps reporting `Trojan:Win32/Wacatac.B!ml`, also use:

https://www.microsoft.com/en-us/wdsi/filesubmission

Select the submission as a false positive, attach the release file and provide hash, version, detection and behavior.

## Text ready for the report

> Subject: False positive report - MoliOptimizer v5.2.0 - Molinays
>
> We are reporting a false positive for MoliOptimizer v5.2.0, a Windows optimization application published by Molinays.
>
> File: [file name]
> SHA-256: [hash of the signed build]
> Version: 5.2.0
> Detection: [exact McAfee/SecureAge name]
> VirusTotal: [report link]
>
> MoliOptimizer scans hardware, installed applications, services and startup entries. It applies only user-selected optimizations, creates a backup before changes, and provides a restore function. The application uses PowerShell 5.1 for system operations and requests administrator rights only for registry, services, Appx and power changes. It does not install a service or driver and does not use command-and-control infrastructure. The web edition serves its UI to WebView2 from memory and does not open an HTTP listener.
>
> Please review the detection and reclassify the file if it is confirmed clean. This submitted build is unsigned; a trusted code-signing certificate is not available for it.
>
> Repository: https://github.com/Molinays/MoliOptimizer

## After submitting

- Do not disable McAfee, SecureAge or Defender and do not add exclusions.
- The payload is a standard compressed archive: UI, bridge and scripts are not loose on disk, but the packaging is not designed to evade an engine. If the vendor asks for an unobfuscated build for analysis, provide the artifact from `Build-All.ps1 -Transparent` together with the signed one.
- Rescan the file on VirusTotal after the vendor replies and check that the detections are gone.
- Version 5.2 continues to avoid `ps2exe` (Fast), a local HTTP server (web) and an external .NET launcher (WebSingle). If an engine still detects the file, the appropriate next steps are a trusted signature and vendor reclassification, not additional packing or obfuscation.
- Each release has new hashes: upload the new files to VirusTotal for a fresh analysis.

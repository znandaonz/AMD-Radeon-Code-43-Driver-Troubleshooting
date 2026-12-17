# AMD Radeon Code 43 — Driver Troubleshooting

A Windows troubleshooting case study documenting the investigation and resolution of an AMD Radeon integrated graphics driver problem on an HP ProBook 445 G7.

## Overview

The laptop's integrated AMD Radeon Graphics adapter was not loading the AMD display driver correctly. Windows temporarily used **Microsoft Basic Display Adapter** instead of the AMD driver. The investigation used PowerShell, Plug and Play device information, Windows driver inventory, and system diagnostics.

The issue was resolved after installing AMD Display Driver **31.0.21018.23005**.

## System

| Component | Details |
|---|---|
| Laptop | HP ProBook 445 G7 |
| Processor | AMD Ryzen 5 4500U |
| Graphics | AMD Radeon Graphics (integrated, Renoir) |
| Operating system during final test | Windows 10 Pro |
| GPU hardware ID | `PCI\\VEN_1002&DEV_1636&SUBSYS_8730103C&REV_C3` |

## Problem

The AMD graphics device had previously reported **Code 43** and a related **LiveKernelEvent 1b0**. During investigation, Windows showed **Microsoft Basic Display Adapter** as the active display device.

This indicated that the expected AMD display driver was not active at that point. The exact initiating cause was not conclusively established.

## Investigation

The troubleshooting process included:

1. Checked the display adapter and Plug and Play status with PowerShell.
2. Inspected the GPU hardware ID to identify the exact AMD device.
3. Used `pnputil` to inspect driver packages associated with the device.
4. Checked installed driver packages with `Get-WindowsDriver -Online -All`.
5. Reviewed Windows system events and graphics-related failure reports.
6. Ran Windows image and system-file checks using DISM and SFC.
7. Installed AMD Display Driver **31.0.21018.23005**.
8. Verified the active adapter, driver version, and device status.

## Key diagnostic commands

```powershell
Get-PnpDevice -Class Display |
    Format-Table FriendlyName, Status, ProblemCode, InstanceId -AutoSize

Get-CimInstance Win32_VideoController |
    Select-Object Name, DriverVersion, Status

pnputil /enum-devices /class Display /drivers

Get-WindowsDriver -Online -All |
    Where-Object ProviderName -Match "AMD" |
    Format-Table Driver, OriginalFileName, ClassName, ProviderName, Version -AutoSize

DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

## Result

After installing AMD Display Driver **31.0.21018.23005**, the device was verified as:

| Check | Verified result |
|---|---|
| Display adapter | AMD Radeon(TM) Graphics |
| PnP status | OK |
| Problem code | 0 |
| Driver version | 31.0.21018.23005 |
| Windows video controller status | OK |

The AMD adapter was active and Windows no longer reported the previous Code 43 state at the time of final verification.

## Root-cause assessment

The evidence points to a **graphics driver installation, selection, or binding problem**: Windows was using its generic Microsoft display adapter while the AMD driver package was present in the Driver Store. Installing the working AMD display driver restored normal device operation.

The available evidence does not prove what originally triggered the driver failure. A Windows update, driver-package conflict, operating-system compatibility issue, or another initialization failure was not individually confirmed. The investigation also did not establish a hardware defect.

## Skills demonstrated

- Windows desktop troubleshooting
- PowerShell diagnostics
- Plug and Play device investigation
- Windows driver and Driver Store inspection
- DISM and SFC system integrity checks
- Event-log investigation
- Evidence-based root-cause analysis
- Technical documentation

## Evidence

Add your own screenshots to the `evidence/` folder:

- `before-error.png` — original error or Microsoft Basic Display Adapter state
- `driver-investigation.png` — PowerShell driver inventory and device investigation
- `after-fix.png` — AMD Radeon Graphics active
- `verification.png` — final driver version and status

Only include genuine screenshots from your own troubleshooting. Do not recreate or fabricate historical error screenshots.

## Notes

This is a personal troubleshooting case study, not an official AMD or HP repair procedure. Driver versions and results are specific to the system tested.

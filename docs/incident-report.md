# Incident Report: AMD Radeon Code 43

## Summary

An HP ProBook 445 G7 with an AMD Ryzen 5 4500U experienced an AMD integrated graphics driver problem. Windows at one stage identified the device as Microsoft Basic Display Adapter. Previous diagnostics included Code 43 and LiveKernelEvent 1b0 reports.

The issue was resolved during the final test after installing AMD Display Driver 31.0.21018.23005.

## Environment

- Laptop: HP ProBook 445 G7
- CPU: AMD Ryzen 5 4500U
- GPU: AMD Radeon Graphics (Renoir)
- GPU hardware ID: PCI\VEN_1002&DEV_1636&SUBSYS_8730103C&REV_C3
- Final tested OS: Windows 10 Pro

## Troubleshooting timeline

1. Investigated the display adapter status and previous Code 43 reports.
2. Reviewed LiveKernelEvent 1b0 and Windows system event information.
3. Changed from Windows 11 Pro to Windows 10 Pro; the graphics problem still appeared, so the OS change alone did not resolve it.
4. Inspected the device using Get-PnpDevice and identified Microsoft Basic Display Adapter as the active adapter.
5. Used pnputil to inspect device driver candidates and found an AMD extension package as well as the generic Microsoft display driver.
6. Used Get-WindowsDriver to inspect AMD packages in the Driver Store. AMD Display Driver 31.0.21018.23005 was present in the package inventory but was not active at the time of that inspection.
7. Installed AMD Display Driver 31.0.21018.23005.
8. Verified that AMD Radeon(TM) Graphics was active with status OK and problem code 0.

## Final verification

| Property | Result |
|---|---|
| Adapter name | AMD Radeon(TM) Graphics |
| Driver version | 31.0.21018.23005 |
| PnP status | OK |
| Problem code | 0 |
| Win32 video controller status | OK |

## Root-cause assessment

The strongest supported conclusion is that Windows was not using the correct AMD display driver during the failure. It was using Microsoft Basic Display Adapter, despite AMD driver packages being present in the Driver Store. Installing the working AMD driver restored normal operation.

The precise initiating cause remains unconfirmed. The evidence does not establish whether Windows Update, a driver-package conflict, OS compatibility, or another initialization failure triggered the issue. It also does not prove a hardware fault.

## Tools used

- PowerShell
- Get-PnpDevice
- Get-CimInstance
- pnputil
- Get-WindowsDriver
- DISM
- System File Checker (SFC)
- Windows Event Viewer / Get-WinEvent

## Lessons learned

- A driver package being present in the Driver Store does not mean it is the active driver.
- Verify the active adapter, driver version, and PnP problem code after installing a driver.
- Change one variable at a time and record before-and-after evidence.
- Do not claim a hardware failure or a specific software trigger without supporting evidence.

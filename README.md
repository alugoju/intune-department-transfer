# Intune Department Transfer Tool
### Automated Department Move — Eliminates Device Reimaging

[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue)](https://docs.microsoft.com/en-us/powershell/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## The Problem

When employees move between departments, most organizations reimage the device entirely. That means 3-4 hours of downtime per device, a help desk ticket, a technician touch, and the employee loses their setup. At scale this adds up to thousands of hours of lost productivity every year.

## The Solution

This tool eliminates the reimage entirely. Deployed as a Win32 app in Intune and advertised as Available to help desk users through Company Portal. The help desk technician selects the department moving FROM and moving TO, clicks Confirm, and walks away. Apps automatically uninstall and reinstall within 30 minutes.

## Key Results

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Department transfer time | 3-4 hours | 30 minutes | 85% reduction |
| Technician steps | Full reimage process | One dropdown selection | Near zero |
| Employee downtime | 3-4 hours | 30 minutes app swap | 85% reduction |

## How It Works

The script does two things automatically via Microsoft Graph API.

First it updates the Autopilot Group Tag so the device is associated with the new department. Second it adds the device to the old department Azure AD uninstall group, which triggers Intune to automatically uninstall old department apps and install new department apps through existing dynamic group assignments.

## Prerequisites

- Azure AD App Registration with these permissions:
  - Device.ReadWrite.All
  - GroupMember.ReadWrite.All
  - DeviceManagementServiceConfig.ReadWrite.All
- Win32 app deployment configured in Intune
- Department apps assigned to Azure AD dynamic groups
- Help desk users in Company Portal user group

## Deployment

Deploy DepartmentMove.ps1 as a Win32 app in Intune. Advertise as Available to help desk user group through Company Portal. No admin intervention required after initial setup.

## Author

**Narasimha Rao Alugoju**
Applications Systems Architect Advisor
Peraton Enterprise Solutions LLC, Herndon, Virginia, USA

Published research on enterprise endpoint management:
- Alugoju, N. "Modern Endpoint Management: Enhancing Security and Compliance in the Enterprise." JRTCSE, 2023.
- Alugoju, N. "Data Protection in the Cloud." IJRASET, 2024.

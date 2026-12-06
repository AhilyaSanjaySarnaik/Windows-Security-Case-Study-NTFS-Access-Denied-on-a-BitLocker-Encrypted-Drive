
# Windows Security Case Study: NTFS Access Denied on a BitLocker-Encrypted Drive

## 1. Overview

This case study documents the investigation and resolution of an access control issue affecting a BitLocker-encrypted NTFS drive on a Windows system.

The objective was to restore legitimate user access without compromising encryption, modifying unnecessary security settings or formatting the drive.

## 2. System Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 |
| Affected Drive | E: |
| File System | NTFS |
| Storage Capacity | 48.83 GB |
| Encryption | BitLocker |
| Encryption Algorithm | XTS-AES 128 |
| Tools | Disk Management, CMD, manage-bde, icacls |

## 3. Problem Statement

The E: drive was visible in Windows File Explorer but returned an **Access Denied** error when accessed through the normal user interface.

However, an elevated Command Prompt could successfully list the drive's contents.

## 4. Investigation

### 4.1 Partition Health

Disk Management was accessed using:

```cmd
diskmgmt.msc
```

The partition was recognised as Healthy with an NTFS file system.

### 4.2 BitLocker Verification

```cmd
manage-bde -status E:
```

**Observations:**

- Encryption percentage: 100%
- Protection status: On
- Lock status: Unlocked
- Automatic unlock: Enabled

BitLocker locking was therefore ruled out as the immediate cause.

### 4.3 File Accessibility

```cmd
dir E:\
```

The elevated Command Prompt successfully listed existing files and directories, confirming that the drive contents were accessible with administrative privileges.

### 4.4 NTFS Permission Analysis

```cmd
icacls E:\
```

Initial permissions:

```text
BUILTIN\Administrators:(F)
BUILTIN\Administrators:(OI)(CI)(IO)(F)
NT AUTHORITY\SYSTEM:(F)
NT AUTHORITY\SYSTEM:(OI)(CI)(IO)(F)
```

The normal user account had no explicit access permissions at the drive root.

## 5. Root Cause Analysis

The immediate cause was a restrictive NTFS Access Control List (ACL).

Administrative access was available through an elevated security token, while the standard user context used by File Explorer lacked the required permissions.

The underlying event that originally modified the ACL could not be established.

## 6. Remediation

The active Windows user account was identified using:

```cmd
whoami
```

Modify permissions were granted to the identified account using an elevated Command Prompt:

```cmd
icacls E:\ /grant "<COMPUTER>\<USERNAME>:(OI)(CI)M"
```

Permission flags:

| Flag | Description |
|---|---|
| OI | Object Inheritance |
| CI | Container Inheritance |
| M | Modify |
| F | Full Control |
| IO | Inherit Only |

Modify permissions were selected instead of Full Control to avoid granting unnecessary administrative permissions.

Existing Administrator and SYSTEM permissions were preserved.

## 7. Validation and Results

The updated ACL was verified using:

```cmd
icacls E:\
```

| Validation | Result |
|---|---|
| Partition recognised | Passed |
| BitLocker unlocked | Passed |
| Administrative file access | Passed |
| User ACL restored | Passed |
| File Explorer access | Restored |
| Drive formatting | Not required |
| BitLocker decryption | Not required |

Normal user access was successfully restored.

## 8. Security Concepts Demonstrated

- NTFS Access Control Lists (ACLs)
- Access Control Entries (ACEs)
- Discretionary Access Control (DAC)
- Windows User Account Control (UAC)
- Security access tokens
- Principle of Least Privilege
- BitLocker encryption
- Root cause analysis
- Non-destructive troubleshooting

## 9. Lessons Learned

An encrypted drive can be successfully unlocked while remaining inaccessible due to operating system-level authorization restrictions.

Encryption and access control must be investigated independently before performing potentially destructive recovery procedures.

This case demonstrates the importance of evidence-based troubleshooting, targeted permission remediation and preserving existing security controls.

---

**Author:** Ahilya Sanjay Sarnaik

**Category:** Windows Security | IT Support | Access Control | Security Troubleshooting

**Date:** December 2026

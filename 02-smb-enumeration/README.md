# SMB Enumeration and Security Assessment

## Overview

This project demonstrates a hands-on security assessment of SMB services using Nmap, enum4linux, and smbclient.

Following the network reconnaissance phase, the objective was to enumerate SMB users and shares, assess password policies, identify insecure configurations, and validate their security impact within a controlled environment.

## Lab Environment

- **Testing machine:** Kali Linux
- **Target machine:** Metasploitable
- **Target IP:** 10.6.6.129
- **Virtualization:** VMware
- **Network:** Isolated private lab network
- **Tools:** Nmap, enum4linux, smbclient

> All tests were performed against an intentionally vulnerable virtual machine in an authorized and isolated lab environment.

## Objectives

- Identify exposed SMB services
- Enumerate users and groups
- Discover available network shares
- Assess password security policies
- Identify anonymous access permissions
- Validate unauthorized write-access risks using a harmless test file

## 1. SMB Service Discovery

Following the initial network reconnaissance, ports 139 and 445 were identified as potential SMB-related services.

| Port | Service |
|---|---|
| 139/tcp | netbios-ssn |
| 445/tcp | microsoft-ds |

The target was selected for further SMB enumeration.

## 2. User Enumeration

Enum4linux was used to enumerate user accounts on the target system.

```bash
enum4linux -U 10.6.6.129
```

![SMB user enumeration](images/01-user-enumeration.png)

The enumeration revealed multiple user and service accounts, as well as the WORKGROUP configuration.

The server also permitted anonymous SMB sessions without a username or password.

**Security impact:** Anonymous enumeration exposes internal account information that could facilitate further unauthorized access attempts.

## 3. Share Enumeration

Available SMB shares were identified using enum4linux.

```bash
enum4linux -Sv 10.6.6.129
```

![SMB share enumeration](images/02-share-enumeration.png)

Five shares were discovered:

| Share | Description |
|---|---|
| print$ | Printer drivers |
| tmp | Temporary file share |
| opt | Disk share |
| IPC$ | Inter-process communication |
| ADMIN$ | Administrative share |

The `tmp` share was identified as accessible without valid credentials.

**Security impact:** Improperly configured network shares may expose internal resources to unauthorized users.

## 4. Password Policy Assessment

The SMB password policy was retrieved and analyzed.

```bash
enum4linux -P 10.6.6.129
```

![Password policy enumeration](images/03-password-policy.png)

![Account lockout policy](images/04-lockout-policy.png)

The following weaknesses were identified:

- Minimum password length of five characters in the main policy output
- Password complexity disabled
- No password history requirement reported
- No account lockout threshold configured

The partial rpcclient output reported a different minimum password length of zero. This discrepancy would require additional verification in a production assessment.

**Security impact:** Weak password requirements and the absence of account lockout controls increase exposure to password guessing attacks.

## 5. Anonymous File Access Validation

The accessible SMB share was investigated using smbclient.

```bash
smbclient //10.6.6.129/tmp
```

A harmless text file was successfully uploaded through an anonymous SMB session.

![Anonymous SMB file transfer](images/05-anonymous-file-transfer.png)

The file appeared in the remote directory listing, confirming that anonymous users could upload files to the exposed share.

**Security impact:** Anonymous write access compromises the integrity of shared resources and could allow unauthorized file storage or modification.

## Key Findings

| Finding | Qualitative Risk |
|---|---|
| Anonymous SMB sessions permitted | Medium |
| User account information exposed | Medium |
| Weak password policy | High |
| No account lockout threshold | High |
| Anonymous write access to SMB share | High |
| Legacy Samba 3.0.20 service | High |

Risk levels are qualitative assessments within the context of this lab.

## Security Recommendations

- Disable unnecessary anonymous and guest SMB access.
- Restrict share permissions according to the principle of least privilege.
- Enforce strong password requirements.
- Implement appropriate authentication rate limiting and account lockout controls.
- Upgrade outdated Samba versions.
- Disable legacy SMB protocols where possible.
- Monitor SMB authentication attempts and file access activity.

## Conclusion

This assessment demonstrates how SMB enumeration can reveal insecure configurations, exposed account information, weak authentication policies, and excessive share permissions.

The successful anonymous file transfer confirmed that the identified misconfiguration had a practical security impact beyond simple service discovery.

## Skills Demonstrated

- Network and service enumeration
- SMB security assessment
- User and share enumeration
- Password policy analysis
- Security misconfiguration validation
- Risk assessment and remediation recommendations

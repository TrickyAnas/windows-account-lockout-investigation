
# Windows Account Lockout — Incident Summary

## 1. Incident Overview

- **Incident type:** Authentication / Account Lockout
- **Environment:** University-managed Windows workstation
- **Affected user:** University staff member (anonymised)
- **Status:** Access restored; root cause unconfirmed

## 2. Incident Description

A university staff member was unable to sign in to a university-managed Windows computer using their university account.

Windows displayed a message indicating that the account was locked, preventing the user from accessing the workstation.

## 3. Troubleshooting Performed

The computer was restarted.

Following the restart, the staff member was able to sign in successfully.

## 4. Outcome

Access to the workstation was restored.

However, the underlying cause of the account lockout was not identified.

It was also not established whether restarting the workstation directly contributed to the successful login or whether the account had been unlocked through another process.

## 5. Initial Assessment

Potential explanations include:

- Multiple unsuccessful authentication attempts.
- An account lockout triggered by university security policies.
- Repeated authentication attempts from another device or service.
- An authentication issue involving the university's identity infrastructure.

These possibilities require further evidence before any root cause can be established.

## 6. Investigation Objectives

- Understand Windows account lockout mechanisms.
- Identify possible causes of account lockouts.
- Examine relevant Windows Security event IDs.
- Understand how administrators investigate authentication failures.
- Identify appropriate troubleshooting and remediation procedures.

## 7. Investigation Limitations

I did not have access to the university's domain controller, authentication logs or account management systems.

Consequently, the actual cause of the incident cannot be confirmed.

# Example Lab Write-Up

## Summary

- **Platform:** PortSwigger Web Security Academy
- **Category:** SQL Injection
- **Difficulty:** Apprentice
- **Status:** Not started
- **Date completed:** 
- **Lab link:** 

## Vulnerability Found

SQL injection in a user-controlled input.

## Vulnerability Description

Explain in your own words how the application lets input change the meaning of a database query.

## Lab Objective

Describe the goal of the lab.

## Recon and Observations

- Endpoint:
- Parameter:
- Interesting behavior:

## Exploitation Steps

1. Identify the vulnerable input.
2. Test with a harmless probe.
3. Confirm the application behavior changes.
4. Use the final payload to solve the lab.

## Payloads Used

```text
Add payloads here.
```

## Evidence

```text
Add screenshot links here, for example:
![Successful exploit](screenshots/03-successful-exploit.png)
```

## Root Cause

The application likely builds a SQL query using unsafely concatenated user input.

## Remediation

Use parameterized queries or prepared statements so user input is treated as data, not executable SQL.

## What I Learned

Write the key takeaway in your own words.

## References

- PortSwigger Web Security Academy:
- OWASP SQL Injection Prevention Cheat Sheet:


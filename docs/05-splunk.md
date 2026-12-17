# 5. Splunk (SPL)

[← Previous: Hardening](04-hardening.md) · [Back to overview](../README.md)

## Failed login alert

This alert watches the domain controller for Event ID 4771 (failed Kerberos login). It runs every 5 minutes, checks the last 15 minutes, and triggers when one account has 5 or more failures. The account lockout limit is 10, so the alert triggers before the account is locked.

```spl
index=windows host=DC01 EventCode=4771
| stats count as failed_attempts values(Client_Address) as source_ip by Account_Name
| where failed_attempts >= 5
```

### Finding a gap in the logs

I tested the account lockout policy by entering the wrong password 10 times for the test user `JDOE`. WS01 logged the failures as Event ID 4625 and the DC logged the lockout as 4740, but the DC logged no 4771 events. The DC was rejecting the passwords but wasn't set to record failed Kerberos logins.

I turned on failure logging for Kerberos through Group Policy and ran the same test again. This time, all 10 failures showed up in Splunk as 4771 events.

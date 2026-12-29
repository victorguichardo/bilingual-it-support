# IT Onboarding & Offboarding Checklist for Small Businesses
### Lista de verificación de TI para ingreso y salida de empleados (pequeñas empresas)

**Portfolio sample by Victor Guichardo — IT Support & Systems Specialist (bilingual English/Spanish).**
Adapt each item to your tools and policies. Check off, date, and initial each step;
keep the completed checklist with the employee's HR file.

Employee: ______________________  Role/Department: ______________________
Manager: _______________________  Start/End date: ________________________
IT contact: _____________________  Ticket #: ______________________________

---

## A. Onboarding — before the first day
- [ ] Confirm role, department, manager, start date, and work location (onsite/remote/hybrid)
- [ ] Determine access level: which systems, shared folders, and applications the role needs
- [ ] Create user account (Active Directory / Microsoft 365 / Google Workspace) with standard naming
- [ ] Add account to the correct security groups — least privilege, no admin rights by default
- [ ] Create email mailbox and add to required distribution lists / shared mailboxes
- [ ] Enable multi-factor authentication (MFA) enrollment for first sign-in
- [ ] Prepare computer: image/update OS, install standard applications, antivirus/EDR active
- [ ] Assign equipment and record asset tags/serial numbers (laptop, monitor, phone, headset)
- [ ] Set up VPN / remote access if applicable, with MFA
- [ ] Grant access to line-of-business applications; confirm licenses are available
- [ ] Prepare welcome note: how to sign in, change password, and contact IT support

## B. Onboarding — first day / first week
- [ ] Employee signs in, changes temporary password, enrolls MFA
- [ ] Verify email, calendar, printing, shared folders, and key applications work
- [ ] Confirm permissions match the role — test one allowed and one restricted resource
- [ ] Brief employee on acceptable use, password policy, and phishing reporting
- [ ] Schedule a 1-week check-in to catch access gaps early
- [ ] File signed equipment receipt and completed checklist

## C. Role change / transfer
- [ ] Remove access from the previous role before adding new access
- [ ] Update group memberships, distribution lists, and application roles
- [ ] Re-confirm manager approval for any elevated permissions
- [ ] Document changes with date and approver

## D. Offboarding — as soon as departure is confirmed
- [ ] Confirm last working day/time and whether access ends immediately
- [ ] Notify IT in advance for planned departures; same-day for involuntary exits
- [ ] Plan mailbox/data handover with manager (forwarding, shared files, ownership transfer)
- [ ] Collect equipment list to recover (laptop, phone, keys, badges, tokens)

## E. Offboarding — last day (in this order)
- [ ] Disable user account (do not delete yet) at the agreed time
- [ ] Revoke active sessions and MFA methods; reset password
- [ ] Remove from security groups, distribution lists, and shared mailboxes
- [ ] Disable VPN / remote access and third-party application accounts
- [ ] Transfer ownership of files/documents to manager or designated employee
- [ ] Set mailbox auto-reply / forwarding per company policy and retention rules
- [ ] Recover and inspect equipment; record asset tags returned
- [ ] Wipe/reimage returned devices before reassignment, per policy
- [ ] Remove phone number/extension from directory and call queues

## F. Offboarding — after departure
- [ ] Keep disabled account and mailbox for the retention period in company policy
- [ ] Delete account and data only after retention period and manager/HR approval
- [ ] Review audit logs for unusual activity before deletion, if policy requires
- [ ] Close ticket with dates, approvals, and equipment status

## Security reminders
- Never share passwords; IT will never ask for an employee's password.
- Least privilege: grant only the access the role requires, review quarterly.
- Review inactive and disabled accounts regularly (see the companion AD report sample).
- Document every access change: who approved it, when, and why.

---
*Sample document. Adapt to your environment and have HR/management approve before use.
Prepared by Victor Guichardo, IT Support & Systems Specialist — bilingual English/Spanish.
CompTIA Security+ and Network+ in progress.*


## Ticket templates (copy/paste)

### New hire request
- Name / start date / manager / department:
- Role and access level (least privilege):
- Equipment needed (laptop, monitors, phone):
- Applications and shared folders:
- MFA enrollment scheduled: yes/no

### Leaver request
- Name / last day / manager:
- Disable account at (date/time):
- Mailbox/files transfer to:
- Equipment return confirmed: yes/no
- Licenses to reclaim:

### Access change request
- User / current access / requested access:
- Business reason:
- Manager approval (name/date):
- Expiry date for temporary access:

## Priority guide
- P1: whole team/company down, security incident - respond immediately
- P2: one user fully blocked from working - same day
- P3: degraded but working - next business day
- P4: request/question - scheduled

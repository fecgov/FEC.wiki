Security events will be reviewed every Wednesday. Logs are available via https://logs.fr.cloud.gov. Make github issues for each undiscovered problems. For any incidents that happen regarding accounts, notify the FEC CISO, Jay Ribeiro, and follow the [18F incident response handbook](https://handbook18f.gov/security-incidents/).

The development team will have a rotation of log duty. Scheduling people for their rotation will be managed by the system owner. This is added in the FEC team calendar, with the assignee added as the guest for that day.

Checklist:
1. Create a github issues to track this Security Event Review.
1. Review Gemnasium for all repositories and open a ticket for all "red" alerts.
2. Review production logs for account creations, ensure these were approved in [a ticket](https://github.com/18F/fec-accounts).
3. Review production logs for account permission elevations, ensure these were approved in [a ticket](https://github.com/18F/fec-accounts).
4. Review actionable security events on production logs for successful and unsuccessful account logon events, account management events, object access, policy change, privilege functions, process tracking, system events, all administrator activity, authentication checks, authorization checks, data deletions, data access, data changes, and permission changes.
5. Deactivate any accounts for people who have left the team.
6. Note any findings in the Security Event Review issue.
7. Close the Security Event Review issue.


----
## Example searches and checks
- FEC-CMS https://gemnasium.com/github.com/18F/fec-cms
- FEC-EREGS https://gemnasium.com/github.com/18F/fec-eregs
- FEC-PATTERN-LIB https://gemnasium.com/github.com/18F/fec-pattern-library
- FEC-SHIPPER https://gemnasium.com/github.com/18F/fec-shipper
- FEC-STYLE https://gemnasium.com/github.com/18F/fec-style
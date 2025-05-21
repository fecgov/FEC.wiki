Security events will be reviewed every Wednesday. Make github issues for each problem identified. For any incidents that happen regarding accounts, notify the FEC CISO, Wenchun Jiang, and follow the [18F incident response handbook](https://handbook.18f.gov/security-incidents/).

The development team will have a rotation of log duty. Scheduling people for their rotation will be managed by the system owner during sprint planning. 

Checklist:
1. If reviewing during week 2 of a sprint, create github issues for next sprint and tag them with the proper milestone. 
2. Review [Snyk](https://github.com/fecgov/FEC/wiki/Security-Event-Review-Checklist#vulnerabilities) for all repositories and:
* Open a ticket for all alerts, including a due date (15 days for critical, 30 days for high, 60 days for medium, and 90 days for low). 
Example title: `[Snyk: Med] Open Redirect (Due 10/8/18)`
* Make sure open alerts are tagged with a milestone/sprint that is scheduled to be deployed **before** the due date. 
* Notify PM's in #product-management channel in Slack if open alerts are getting close to their deadline
3. Review [production logs](https://github.com/fecgov/FEC/wiki/Security-Event-Review-Checklist#search-logs) for account creations, ensure these were approved in [a ticket](https://github.com/18F/fec-accounts), and verify that the number of service keys in cloud.gov is unchanged.
4. Review [production logs](https://github.com/fecgov/FEC/wiki/Security-Event-Review-Checklist#search-logs) for account permission elevations, ensure these were approved in [a ticket](https://github.com/18F/fec-accounts)
5. Review actionable security events on production logs for successful and unsuccessful account logon events, account management events, object access, policy change, privilege functions, process tracking, system events, all administrator activity, authentication checks, authorization checks, data deletions, data access, data changes, and permission changes.
6. Deactivate any accounts for people who have left the team.
7. Note any findings in the Security Event Review issue.
8. Close the Security Event Review issue.

[See all Security Event Review issues here](https://github.com/fecgov/openFEC/issues?utf8=%E2%9C%93&q=is%3Aissue%20log%20review)

----
# Example searches and checks
## Vulnerabilities
SNYK DASHBOARD: https://snyk.io/org/fecgov/projects
- FEC-CMS: [package.json](https://snyk.io/org/fecgov/project/2a97cddb-4b62-4d54-b18f-3b85d55a5e10/) and [requirements.txt](https://snyk.io/org/fecgov/project/ff0dca01-794e-4c1c-bf1f-0c0f8932fadd/)
- OPENFEC [package.json](https://snyk.io/org/fecgov/project/d0baf872-87d8-4d68-80a5-cb52a6d0f57b), [requirements.txt](https://snyk.io/org/fecgov/project/a95ea997-b012-4b3b-a026-2fdbe6ac0398), 
[requirements_dev.txt](https://app.snyk.io/org/fecgov/project/2a83db7a-d65a-4acc-81f4-5e553aaf20f0)
and [flyway](https://snyk.io/org/fecgov/project/e6c155e9-f0ac-4a49-98fa-83c24f5b74b3)
- FEC-EREGS repo is archived on May 22, 2024 and is this project is deleted from snyk dashboard as well. Forked fecgov repos, parser, site and core are also archived. 
- FEC-PATTERN-LIBRARY [package.json](https://snyk.io/org/fecgov/project/0e33b068-0c21-4956-8f86-a63eec4b306e)

If you haven't done so yet, you can also sign up for a free open-source account with Snyk and make a specialized dashboard and get security alerts mailed to you.

## Search logs
Compare account creation to [account approvals](https://github.com/fecgov/fec-accounts/issues?utf8=%E2%9C%93&q=is%3Aissue%20)

Look for account creations and other security events
in Kibana. Search for `User change` event in the logs. 

For example: 
[CMS accounts created or edited in the past 14 days](https://logs.fr.cloud.gov/goto/8417b02de388caa962aad4952722ae31?security_tenant=fec-beta-fec)

## check cloud.gov users
Check or via [dashboard](https://dashboard.fr.cloud.gov/#/org/682385ac-2b1e-44d1-a0d3-7c79a4dd7fcd) click on our organization name and select the users section. Users need to be out of all spaces before you can use the dashboard tool to remove them as org users.

Note that deployer accounts have long, random strings for their names.

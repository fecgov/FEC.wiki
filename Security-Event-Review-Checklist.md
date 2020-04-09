Security events will be reviewed every Wednesday. Make github issues for each problem identified. For any incidents that happen regarding accounts, notify the FEC CISO, Wenchun Jiang, and follow the [18F incident response handbook](https://handbook.18f.gov/security-incidents/).

The development team will have a rotation of log duty. Scheduling people for their rotation will be managed by the system owner during sprint planning. 

Checklist:
1. If reviewing during week 2 of a sprint, create github issues for next sprint and tag them with the proper milestone. 
2. Review [Snyk](https://github.com/fecgov/FEC/wiki/Security-Event-Review-Checklist#vulnerabilities) for all repositories and:
* Open a ticket for all alerts, including a due date (30 days for high, 60 days for medium, and 90 days for low). 
Example title: `[Med] Snyk: Open Redirect (due 10/8/18)`
* Make sure open alerts are tagged with a release that ends before the due date. 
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
- OPENFEC [package.json](https://snyk.io/org/fecgov/project/d0baf872-87d8-4d68-80a5-cb52a6d0f57b), [requirements.txt](https://snyk.io/org/fecgov/project/a95ea997-b012-4b3b-a026-2fdbe6ac0398), and [flyway](https://snyk.io/org/fecgov/project/e6c155e9-f0ac-4a49-98fa-83c24f5b74b3)
- FEC-EREGS [package.json](https://snyk.io/org/fecgov/project/7640204d-4317-435a-8409-8450d50c68c4) and [requirements.txt](https://snyk.io/org/fecgov/project/5e01de94-91bc-43d8-90b1-8843384b4b26)
- FEC-PATTERN-LIBRARY [package.json](https://snyk.io/org/fecgov/project/0e33b068-0c21-4956-8f86-a63eec4b306e)

Note: We're going to wait until sprint 12.3 to add the regulations-site, parser, and core repos

If you haven't done so yet, you can also sign up for a free open-source account with Snyk and make a specialized dashboard and get security alerts mailed to you.

## Search logs
Compare account creation to [account approvals](https://github.com/18F/fec-accounts/issues?utf8=%E2%9C%93&q=is%3Aissue%20)

Look for account creations and other security events
In Kibana do searches like: 

[cms accounts created and changed the previous week](
https://logs.fr.cloud.gov/app/kibana#/dashboard/App-Overview?_g=(refreshInterval:(display:Off,pause:!f,value:0),time:(from:now-1w%2Fw,mode:quick,to:now-1w%2Fw))&_a=(filters:!(('$$hashKey':'object:2002','$state':(store:appState),meta:(alias:!n,disabled:!f,index:'logs-app*',key:'@source.type',negate:!f,value:APP),query:(match:('@source.type':(query:APP,type:phrase)))),('$$hashKey':'object:6291','$state':(store:appState),meta:(alias:!n,disabled:!f,index:'logs-app*',key:'@cf.app',negate:!f,value:cms),query:(match:('@cf.app':(query:cms,type:phrase))))),options:(darkTheme:!f),panels:!((col:1,id:App-links,panelIndex:1,row:1,size_x:9,size_y:1,type:visualization),(col:1,id:'App-logs-by-source-type-(top-10)',panelIndex:2,row:2,size_x:9,size_y:2,type:visualization),(col:10,id:App-names,panelIndex:3,row:1,size_x:3,size_y:3,type:visualization),(col:1,columns:!('@cf.org','@cf.space','@cf.app','@source.job','@source.component','@source.type','@level','@message'),id:%5Bapp%5D-All-Overview,panelIndex:4,row:4,size_x:12,size_y:5,sort:!('@timestamp',desc),type:search)),query:(query_string:(analyze_wildcard:!t,query:'%22User%20change%22')),title:'App%20-%20Overview',uiState:(P-1:(vis:(legendOpen:!t)),P-3:(vis:(params:(sort:(columnIndex:!n,direction:!n)))))))

[cms accounts created and changed this week](
https://logs.fr.cloud.gov/app/kibana#/dashboard/App-Overview?_g=(refreshInterval:(display:Off,pause:!f,value:0),time:(from:now%2Fw,mode:quick,to:now%2Fw))&_a=(filters:!(('$$hashKey':'object:2002','$state':(store:appState),meta:(alias:!n,disabled:!f,index:'logs-app*',key:'@source.type',negate:!f,value:APP),query:(match:('@source.type':(query:APP,type:phrase)))),('$$hashKey':'object:6291','$state':(store:appState),meta:(alias:!n,disabled:!f,index:'logs-app*',key:'@cf.app',negate:!f,value:cms),query:(match:('@cf.app':(query:cms,type:phrase))))),options:(darkTheme:!f),panels:!((col:1,id:App-links,panelIndex:1,row:1,size_x:9,size_y:1,type:visualization),(col:1,id:'App-logs-by-source-type-(top-10)',panelIndex:2,row:2,size_x:9,size_y:2,type:visualization),(col:10,id:App-names,panelIndex:3,row:1,size_x:3,size_y:3,type:visualization),(col:1,columns:!('@cf.org','@cf.space','@cf.app','@source.job','@source.component','@source.type','@level','@message'),id:%5Bapp%5D-All-Overview,panelIndex:4,row:4,size_x:12,size_y:5,sort:!('@timestamp',desc),type:search)),query:(query_string:(analyze_wildcard:!t,query:'%22User%20change%22')),title:'App%20-%20Overview',uiState:(P-1:(vis:(legendOpen:!t)),P-3:(vis:(params:(sort:(columnIndex:!n,direction:!n))))))
)

## check cloud.gov users
Check or via [dashboard](https://dashboard.fr.cloud.gov/#/org/682385ac-2b1e-44d1-a0d3-7c79a4dd7fcd) scroll to the users section. Users need to be out of all spaces before you can use the dashboard tool to remove them as org users.

Note that deployer accounts have long, random strings for their names.

## Offboarding
When you are offboarding someone who has left the team, first let them know. Be sure to thank them for their contributions and offer to reactivate access if they need it in the future. Create an issue in the fec-accounts repo to track their offboarding. On the ticket, use the checklist below to track if they have the following accounts, and remove them:
- [ ] GitHub groups
- [ ] Wagtail
- [ ] cloud.gov
- [ ] RDS log in
- [ ] Amazon
- [ ] New Relic
- [ ] api.data.gov admin
- [ ] Move user to fecgov Slack #Alumni channel

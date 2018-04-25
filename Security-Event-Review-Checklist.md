Security events will be reviewed every Wednesday. Logs are available via https://logs.fr.cloud.gov. Make github issues for each undiscovered problems. For any incidents that happen regarding accounts, notify the FEC CISO, Jay Ribeiro, and follow the [18F incident response handbook](https://handbook.18f.gov/security-incidents/).

The development team will have a rotation of log duty. Scheduling people for their rotation will be managed by the system owner. This is added in the FEC team calendar, with the assignee added as the guest for that day.

Checklist:
1. Create a github issue to track this Security Event Review.
2. Review [Gemnasium & Snyk](https://github.com/fecgov/FEC/wiki/Security-Event-Review-Checklist#vulnerabilities) for all repositories and open a ticket for all "red" alerts.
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
SNYK: https://snyk.io/org/fecgov/projects
- FEC-CMS https://snyk.io/test/github/fecgov/fec-cms
- FEC-EREGS https://snyk.io/test/github/fecgov/fec-eregs
- FEC-PATTERN-LIB https://snyk.io/test/github/fecgov/fec-pattern-library
- OPENFEC https://snyk.io/test/github/fecgov/openFEC

GEMNASIUM: double-check until May 15
- FEC-CMS https://gemnasium.com/github.com/fecgov/fec-cms
- FEC-EREGS https://gemnasium.com/github.com/fecgov/fec-eregs
- FEC-PATTERN-LIB https://gemnasium.com/github.com/fecgov/fec-pattern-library
- OPENFEC https://gemnasium.com/github.com/fecgov/openFEC

If you haven't done so yet, you can also sign up for a free open-source account with Gemasium and make a specialized dashboard and get security alerts mailed to you.

## Search logs
Compare account creation to [account approvals](https://github.com/18F/fec-accounts/issues?utf8=%E2%9C%93&q=is%3Aissue%20)

Look for account creations and other security events
In Kabana do searches like: 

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

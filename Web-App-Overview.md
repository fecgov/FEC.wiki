# Introduction to beta.fec.gov
The web app is mainly comprised of three repos, each responsible for a section of the site.
* **fec-cms** - Currently the homepage and all CMS (Wagtail) controlled sections of the site. Basically any files not on `/data`.
* **openFEC-web-app** - All pages on `/data`. This grabs API requests from **open-fec** for all campaign finance data. Also holds some misc pages not on the CMS.
* **fec-eregs** - The eRegulations viewer, on `/regulations`.

# High level diagram
[[images/betaFEC-app-overview.png]]

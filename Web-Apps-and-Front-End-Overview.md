The website is mainly comprised of three apps, each responsible for a section of the site.
* **[fec-cms](https://www.github.com/18F/fec-cms)** - Currently the homepage and CMS (Wagtail) controlled sections including Press and Updates.
* **[openFEC-web-app](https://www.github.com/18F/openFEC-web-app)** - All pages on `/data`. This grabs API requests from **[openFEC](https://www.github.com/18F/openfec)** for all campaign finance data. Also holds some other pages like legal resources that are not controlled under the CMS.
* **[fec-eregs](https://www.github.com/18F/fec-eregs)** - The eRegulations viewer, on `/regulations`.

# High level diagram
[[images/betaFEC-app-overview.png]]

# Front-End Overview
The **[fec-style](https://www.github.com/18F/fec-style)** repo is maintained as a NPM package and is intended to host shared styles and functionality across the apps. In addition, each app may contain their own unique stylesheets and JavaScript files.

Welcome to the hostname wiki!

What are the limitations to our url scheme?

### Currently urls are presented in 3 ways

* elastic  **Instance-name**-staging-**user**.runnableapp.com 
* direct   **shortHash**-**Instance-name**-staging-**user**.runnableapp.com
* isolated **parentShortHash**--**Instance-name**-staging-**user**.runnableapp.com

***

Rules of the instance name:
* Should not start with -
* Should not contain --
* Contains the parentShortHash when isolated
* Contains the branch name when auto-forked {{branchName}}-{{instanceName}}
* instance names length is restricted due to subdomain rules
  * 63 characters max
    * 17 used statically
      * dashes -2 (-3 direct, -4 isolated)
      * staging -7
      * shorthash -6
    * {{username}} up to 39


External rules that affect this:
* [Each subdomain must be 63 characters or less in length](https://en.wikipedia.org/wiki/Subdomain)
* Github usernames can be a maximum of 39

Internal rules that affect urls
* isolated urls look like that because the actual name of the instance contains the parent shortHash
* Charon and Navi look at the url from the referrer to determine where to go.  It checks specifically for --
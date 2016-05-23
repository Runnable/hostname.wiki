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
* Names can only be long
  * * -staging- 9
  * * -{{username}} up to 40 (1 + 39) 
  * * shorthash-- (~6 + 2)


External rules that affect this:
* Each subdomain must be 63 characters or less in length
* Github usernames can be a maximum of 39

Internal rules that affect urls
* isolated urls look like that because the actual name of the instance contains the parent shortHash
* Navi looks at the url from the referrer to determine where to go.  It checks specifically for --
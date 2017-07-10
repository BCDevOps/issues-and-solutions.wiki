1. How does OC login work if we’re using github authentication and the github account has 2Factor authentication enabled?

**Answer:**

It works great!  The web login flow will kick off an OAuth authentication with GitHub, which will trigger the 2FA process the user has configured.  If successful, a token is provided that can be used on the command line.  The token is visible at https://console.pathfinder.gov.bc.ca:8443/console/command-line
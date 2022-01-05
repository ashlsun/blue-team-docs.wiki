# Blue Team Incident Nov 6 - Nov 10

## Summary

Our first outage, happened at 10:14 PM on Nov 6th. Around this time our first responder received a notification that the blue.fakeflickr website was down. After restarting tomcat proved ineffective, the rest of the team was notified. The outage lasted 3060 minutes. Our second outage occurred at 01:27 AM, and lasted for 1090 minutes. Surprisingly, none of the team members were notified. Team members learned about this outage retrospectively. The incident was resolved and the site works properly now.  

## Impact

Navigating to the blue.fakeflickr website showed a connection error and when looking at the tomcat logs, there was a mysterious socket exception even though tomcat, postgres, and pkeep all seemed to be working correctly. 

## Timeline:

* Nov 6th 3PM: First responder alerts the rest of the team about the outage
* Nov 6th 3:30PM: The rest of the team tries various methods such as remaking the war file after checking the logs
* Nov 7th 12:30PM: Team members meet up to try and fix the problem but make little progress
* Nov 8th 4:55PM: Team discovers the cause of the outage to be from a recent yum update of the VM reverting changes made in milestone 3A that allowed tomcat to access ports numbered less than port 1024
* Nov 8th 5:05PM: Team quickly makes the fix based on the Atlassian fix shown here: https://confluence.atlassian.com/confkb/permission-denied-error-when-binding-a-port-290750651.html 
* Nov 8th 5:15 PM: Website is successfully up and running again, but without the proper SSL / forwarding process.
* Nov 8th - 9th: Website is intermittently reachable and cannot establish a secure connection
* Nov 9th, 1:27am: The start of a 18hr recorded outage.
* Nov 10th, 5:30pm: Team discovers that the ALB listeners for HTTP and HTTPS should be set up in the reverse order
* Nov 10th, 5:48pm: The listeners were corrected, the site is up again, and can now consistently establish a secure connection.


## Proximate Cause

A crontab command meant to keep the ec2 up to date ended up recausing the port permission errors encountered in milestone 3a. The cause of the second outage is unknown. Perhaps, because our ALB listeners for HTTP and HTTPS were set up in reverse order.


## Contributing Cause

Base configuration of java on the VM does not give permission to access less than ports 1024 and blue.fakeflickr currently serves ports 80 and 443.

## Follow Up

In order to prevent this from happening again, the team reverted the site to serving on ports 8080 and 8443 with the ALB instead serving 80 and 443. Our team will continue to monitor the website investigate the cause of the outages more in-depth.  
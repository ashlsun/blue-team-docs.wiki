# Blue Team Incident 10/22/21 3:18PM
Author: Ashley Sun

## Summary 
At 3:18pm, PagerDuty sent a notification to the first responder via phone and email that blue.fakeflickr.biz had abnormally low application throughput and high response times. At the time first responder had lost their phone and did not receive the notifications. Upon recovering their phone, the first responder acknowledged the incident and restarted Tomcat to fix the issue.

## Impact
The site blue.fakeflickr.biz was unreachable for 1.5 hours on Friday, October 22nd. Looking at the metrics from the past few days, this was near peak traffic hours, with throughput generally hovering around 180 and 120 requests per minute. We estimate roughly 13,500 requests failed during this time.

## Timeline
3:18 PM: First alert sent, not received

3:22 PM: Second alert sent, not received

3:55 PM: Third alert sent, not received

4:10 PM: First responder recovers phone and sees missed notifications

4:12 PM: First responder connects to the VM and finds out that the heap has out of memory. 

4:28 PM: First responder restarts Tomcat and checks to see that the site's response time has returned to normal.

5:00 PM: After monitoring the site for 30 min, the incident was declared resolved.

## Proximate Cause: 
The heap ran out of memory. Additionally, the first responder did not have their phone when called.

## Contributing Cause: 
The root cause is the memory leak in the Java application, which causes the heap out of memory issue from time to time. 

## Resolution: 
The site was monitored for 10 minutes after it returned to normal. Incident was declared resolved. 

## Follow Up Assignments:
The team will look into fixing the memory leak issue on a software level. The 3hr wait period between Level 1 and Level 2 in our team's escalation policy may have also contributed to the length of the 1.5hr downtime. The team will also discuss changing the escalation policy to make sure that other members can respond quickly when first or second responders miss the notification. 

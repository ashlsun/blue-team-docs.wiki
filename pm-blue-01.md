# Blue Team Incident 10/21 5:19PM
Author: Eric Zhu

## Summary 
At 6:59, the first responder received a notification that the blue.fakeflickr application was having abnormally high response time. First responder acknowledged the incident and called on other team members to notify them of the error. The team collaborated and discussed solutions.

## Impact
The blue.fakeflickr aplication had incredibly long response times, at times loading the site in upwards of 30 seconds

## Timeline
6:59 PM: Hadi notices the email from Shelby noting that database queries are running for hours with no results

9:03 PM: Ashley notes that CPU usage is at 100 percent

9:20 PM: Team Jumps on a call to resolve the incident

9:30 PM: The team discovers that Starting from 2PM CPU usage is at 100 percent and at 5 PM CPU usage is used by steal

9:45 PM: Team discovers root cause to be postgresql queries using CPU credits, thereby throttling CPU time

10:08 PM: Team resolves the CPU Credits issue by terminating running postgres process with select pg_cancel_backend(PID);

10:22 PM: Incident closed

## Proximate Cause: 
A member of the business team created unresolved postgres queries that used up the VM’s CPU Credits, thereby throttling the CPU.

## Contributing Cause: 
AWS meters the amount of CPU used by a t2.micro VM. Our VM is granted 6 credits per hour. Using CPU for one minute costs one credit. When credits reach zero, the CPU is throttled to 1/10 speed.

## Resolution: 
The site was monitored for 15 minutes after it returned to normal. Incident was declared resolved. 

## Follow Up Assignments:
The team will look into what caused the specific queries to fail.

# Incident Report: Extended Image Loading Failure
11/16/2021
Sean O'Connor, Blue Team - CS181 Pomona College

From at least Sunday 11/14 through Tuesday 11/16, users of Fakeflickr experienced an extended
period of degraded service during which some site images were unable to load.  The team worked
for three days to resolve the issue, which was found to have multiple causes including
the Elastic File System containing pkeep_orig not being mounted on 3/4 of our virtual machines,
as well as a directory permissions issue with pkeep_cache.

## Timeline:
**11/14 7 PM** - Team meets for the first time since losing team-member Eric and the addition of
new team-member Sean.  Team first attempts code change to resolve assigned bug for the week
in which image date watermarks are sometimes incorrectly displayed as floats.  The team
commits and pulls an attemped fix to one VM, makes a new war and deploys it on that VM as
 a separate webapp alongside the existing site, however the bug does not appear to be
resolved.  During this process, the team notices that some images are failing to load on
the existing site.  Pagerduty alerts also begin to be triggered for image load failures.
The team is unable to determine the cause this evening, but does successfully set up AWS
account and other necessary credentials for their new team-member Sean.  The team finishes
by brainstorming possible causes / directions to pursue.

**11/15 5 PM** - Ashley and Sean meet at Mikey's office hours and continue investigating the
issue.  As a result of prior brainstorming, it's first attempted to restart pkeep and 
ensure the correct arguments are passed pointing to pkeep_orig in the EFS file system.
However, this doesn't resolve the problem.  Service appears further degraded on
Ashley's machine at this point with no images rendering at all; it's discovered that many
error codes are being thrown only for her, which we conclude is due to her IP being
blacklisted by tomcat for causing too many errors when checking the site.  The team
then discovers that the directory in which pkeep_orig was supposed to be mounted is empty
on all but one VM.  Images appear to be rendering correctly on this VM when visited individually.
Mounting is re-attempted but an error code is generated, which the team researches and seems
to indicate the inability to mount from an EFS instance in a different availability zone.
At this point, a crash is also noticed in one pkeep process due to a permission error 
with pkeep_cache; permissions are attempted to be corrected but not done recursively for all
the files necessary.  With help from Mikey, team is able to discover that while DNS lookup
for EFS is unable to happen across availability zones, it can still be mounted by directly
using the EFS ip address instead of its DNS.  Team mounts EFS successfully on all VMs but
images are still not rendering.  Team concludes meeting without being able to resolve the 
issue.

**11/16 11am** - Ashley, Sean, and Maria meet at Mikey's office hours and continue investigating.
It's discovered that pkeep processes are continuing to crash due to a permissions error.
At this point it's also discovered that permissions were not changed correctly the prior night,
and a correct recursive permissions change is made which enables pkeep to function.  Image
loading is now restored for the site and incident is concluded.

## Impact: 
Visitors were unable to see non-cached images on the site for at least two days
(exact start of incident unknown).

## Contributing Causes: 
* Technical Debt from lack of prior milestone completion (EFS not being hooked up to VMs)
* pkeep initially ran as root causing pkeep_cache to be created with root-only access, 
* organizational disruption due to team-change and required work onboarding/ramping up new team-member, 
* lack of documentation on some site aspects requiring repeated work and team information gaps during incident, 
* team knowledge gaps due to sudden team-member loss and lack of knowledge redundancy within team, insufficient verification of site working after 
* migration to scaled-up system (site appeared to work due to cached images displaying and one VM correctly serving images)
* unavailability of new team-member during initial transition period (prior to Sunday) due to "PTO" (birthday trip to Joshua Tree).

## Followup Assignments: 
Add relevant missing information to team documentation (all team members)
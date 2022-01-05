Welcome to the Blue Team Docs! 

This wiki contains all of the notes & resources our team collected over the past few months, from maintaining **blue.fakeflickr.biz**. 

_As of December 18th, 2021, the site is no longer up._ However, these notes still serve as a reminder of what we learned and accomplished this semester, as a 4-person team of 1st-time site reliability engineers, responsible for maintaining and ensuring the reliability of a complex system. 

I hope that, if my future-self ever wants to revisit this experience, these docs can provide an entry-point into understanding the system that served the fakeflickr app and how we built it, step by step.

# Contents of this page
On this page, we have the following sections:
- **Overview** : explains the pieces that make up the whole system and their relationships to each other (on every level, including production, monitoring, postmortems, and deployment)
- **Commands** : useful reference for the command line when connected to an instance
- **How tos** : useful for understanding manual deployment of the app
- **Postmortems** : links to each page detailing a major incident
- **Past milestones** : step-by-step processes for each milestone 

## Overview of system
![Diagram by Mikey Dickerson](https://github.com/ashlsun/blue-team-docs/blob/main/system%20diagram%20by%20mikey%20dickerson.png?raw=true)

In this diagram created by Mikey Dickerson (instructor & author of the original fakeflickr app) you can see all the different pieces that make up the system. 

At the most basic level (**production**), our system is composed of 3 AWS EC2 instances that respond to requests and serve the contents of the website. The application at the root of this website is fakeflickr, a Java photo-sharing webapp that depends on Apache Tomcat and pkeep (which handles image operations like resizing, watermarking, etc. and keeps a cache of images for future requests). These 3 machines are connected through a shared filesystem (AWS EFS) and photo database (AWS RDS). A load balancer sits in front of these machines and distributes requests among all 3 machines, to account for heavy traffic. 

One level up, we have **monitoring**. We use New Relic, which provides observability into our stack. We have policies in place that automatically notify us (through PagerDuty, our alerts/scheduling system) whenever New Relic detects abnormal metrics in the areas we call Golden Signals (unusually high response time, low throughput, high CPU usage, and error percentage). When this happens, one of our on-call team members can `ssh` into our machines, investigate the incident, and respond, or notify the rest of the team so that we can all figure it out together.

After every major incident, our team compiles a **postmortem** which contains the timeline of the incident, an analysis of proximate and contributing causes, and next steps. In the case of recurring incidents and patterns, we file reports/bugs in the Github Issues tracker and look into fixing the root cause of the issue. 

If we want to make changes to the application itself (**development**), our CI/CD pipeline is set up so that when we make edits to the code we want to test, changes to the app are first seen on a staging server, where we can see things in action without affecting production. Then, once we make a pull request to merge that into our production branch, and Github Actions will automatically build the app and deploy it on all 3 of our production machines.


## Helpful commands
Commands that came up often while solving milestones, responding to incidents, etc. There is some overlap between this list and [basic linux commands for beginners](https://maker.pro/linux/tutorial/basic-linux-commands-for-beginners).
### troubleshooting
* `journalctl -eu tomcat` - see tomcat logs in reverse chronological order
   * (used in [[pm blue 03]] to see that a SocketException: Permission Denied error had occurred) 
* `top` - see list of processes and how much CPU they're consuming
   * (used in [[pm blue 01]] to find that postgres was consuming a lot of CPU)
* `history` -  see list of commands that have been run previously
* `host` - find the IP address of a given domain name & vice versa 
   * (used in [[pm-blue-04]] to work around mounting EFS in different availability zones)
### navigating / finding files
* `locate [string]` - quickly find all files with "string" in their name, outputs list of paths 
   * operates on a 1 day old cache of all the files on a system, so may not be totally up to date if you made recent changes
   * (used frequently for many milestones, finding the webapps folder, finding context.xml, server.xml to adjust ports etc.)
* `find [string]` - similar to above, but it searches in the real system
   * (used for deleting every file in the pkeep cache to test Maria's solution in Milestone 9)
* `grep [string] [filename]` - search for a string within a file, multiple files, or another command's output. you can also search using regular expressions ([see more here](https://www.digitalocean.com/community/tutorials/using-grep-regular-expressions-to-search-for-text-patterns-in-linux))
### automation
* `tmux a` run this command as eric to see pkeep running, Ctrl-B and then D to detach (close it without stopping pkeep)
* `sudo crontab -e` edit list of commands to be run periodically (e.g. auto-restarting tomcat and updating the OS is in eric's crontab)
### dealing with permissions
* `sudo su [user]` changing user
* `sudo -u [user] [command]` execute command as another user
   * (used to run psql as user postgres before we switched to RDS)
* `ls -l` see who (owner/groups/everyone) can read/write/execute each file in working directory ([see more here](https://serversforhackers.com/c/linux-permissions))
* `chmod [options] [filename]` modify read/write/execute permission of a file for owner, groups, and everyone ([see more here](https://www.howtogeek.com/437958/how-to-use-the-chmod-command-on-linux/))
* `chown [filename]` set current user as owner of file (add `-r` to recursively own everything inside that directory)
* `usermod -a -G [examplegroup] [exampleusername]`add user to a group ([see more here](https://www.howtogeek.com/50787/add-a-user-to-a-group-or-second-group-on-linux/))

you can also just try adding a sudo in front of everything, though that may be dangerous.

## How to manually deploy changes to fakeflickr

When making a change to the application, you want to start with a copy of the fakeflickr repository. 

### Option 1: On the VM

We have clones of this Github repository in both **eric** and **ashley**'s home directories in all of our VMs. Navigate to the folder with `cd ~/fakeflickr`, and then run `git branch` to make sure that you are on the **blue-dev** branch, or `git checkout blue-dev` to switch to it. You can edit a file within the terminal by running `nano [filename]`. Make sure you commit and push your changes so everybody can stay on the same page! 

### Option 2: On Github

You can also go on the **blue-dev** branch on the github website, commit a change, and run `git pull` from the fakeflickr folder on the VM.

### Deployment 
When you are finished, navigate back to the fakeflickr folder and run `make war`. This will create a file called **photo.war** in the same directory. 

To deploy the war file, move it to the folder **/var/lib/tomcat/webapps**. If you just run `mv photo.war /var/lib/tomcat/webapps` and don't change the name, Tomcat should start serving this as a separate application at **http://[address of VM]:8080/photo**. (however, the last time we tried this, both the application at the root and the one at /photo became unreachable and just gave errors.) To change what is being served at the root (aka **http://[address of VM]:8080**), run `mv photo.war /var/lib/tomcat/webapps/ROOT.war` instead. 

### Other considerations
Depending on the change, it may be necessary to do any of the following:
* Restart tomcat: `sudo systemctl restart tomcat`
* Restart pkeep: `sudo -u eric tmux a` , stop pkeep with Ctrl-C, and then `python2 pkeep_local.py -w 2 -c /srv/photo/pkeep_cache/ -o /mnt/pkeep_orig/`
* Clear the photo cache: `find /srv/photo/pkeep_cache -type f -name \*.jpg -exec rm {} \;`

To make the changes across **blue.fakeflickr.biz**, you would have to log on to all 4 machines and follow the same steps. With Milestone 10, we hope to automate these steps using Github Actions, so that changes can be deployed with every push.



# Postmortems

+ 2021-10-21 [[pm-blue-01]] runaway database queries
+ 2021-10-22 [[pm-blue-02]] memory leak and java heap overflow
+ 2021-11-8  [[pm-blue-03]] yum update port permissions
+ 2021-11-16 [[pm blue 04]] extended image loading failure

# Past milestone docs
## Milestone 3
How to start, stop, and see the status (log output) from tomcat
* Start: `sudo systemctl start tomcat`
* Stop: `sudo systemctl stop tomcat`
* See status: `systemctl status tomcat `

How to start, stop, and see the status of pkeep 
* Start: `tmux a python2 pkeep_local.py -w 2 -c /srv/photo/pkeep_cache/ -o /srv/photo/pkeep_orig/`
* Stop: `tmux a control c`
* See status: `tmux a`

How to start, stop, and access the console to postgresql
* Start: `sudo systemctl start postgres psql `
* Stop: `sudo systemctl stop postgres psql`
* Access the console: `sudo -u postgres psql`

## Milestone 8

### EFS 

1. Set up the EFS file system using with One Zone region us-east-2a (it’s cheaper according to mikey)
2. Set up a new Security Group on VPC for the EFS that allows inbound TCP connections onto port 2049, which is where the EFS binds to the VM (All VM and EFS security groups are VPC Security Groups)
3. Attached the EFS instance to the new Security Group in the EFS Console
4. mounted the EFS file system onto ec2 with the command `sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport fs-0fab40ea3fe8da0f0.efs.us-east-2.amazonaws.com:/ /mnt` 
    1. fs-(…) is the ID of the EFS
    2. us-east-2 is the region the VM and EFS are in
    3. /mnt is the mount target (where in the ec2 the EFS will be held)
5. used `cp -R /srv/photo/pkeep_orig /mnt` to copy the files in pkeep_orig to mnt
6. used `rm-rf /srv/photo/pkeep_orig` to remove the original pkeep_orig
7. opened pkeep tmux session 
8. stopped pkeep using ^C
9. restarted pkeep with `python2 pkeep_local.py -w 2 -c /srv/photo/pkeep_cache/ -o /mnt/pkeep_orig/`

### RDS
1. Set up RDS through AWS
2. Create a dump file to put our previous database info in. Something like `touch database-file.txt`
3. Move everything to this file `pg_dump --host localhost -c -d photo --username postgres > database-file.txt`
4. Create a new database `CREATE DATABASE blueteamdatabase`
5. Move the dump file to the new database system `psql -h blueteamdatabase-1.cz0noi2gwyh0.us-east-2.rds.amazonaws.com -p 5432 -U blueteam blueteamdatabase < database-file.txt`


## Milestone 10 (Github Actions)
### setting up blue stg 
Added eric's pem key to Github Secrets so that Github Actions can ssh & scp to our VM as eric, and then created a yaml file ([.github/workflows/blue-stg.yml](https://github.com/po-cs181sy/fakeflickr/blob/blue-stg/.github/workflows/blue-stg.yml)) that will:
1. install java (so that make war works)
2. make the photo.war
3. copy (scp) the photo.war into the blue-stg machine
4. stop tomcat
5. remove everything that is currently in the webapps folder 
6. move the photo.war in as ROOT.war
7. start tomcat

At this point, we held off on adding the pkeep deployment process because we hadn't applied purple's patches yet, so we still needed to use tmux to start stop pkeep.

### process of applying the purple patch to our blue-stg machine
1.  copied the tar file of patches into the vm with `scp -i Ashley.pem 20211119_patches.tar.gz ashley@ec2-3-144-2-69.us-east-2.compute.amazonaws.com:/home/ashley`
2. `tar -xvf 20211119_patches.tar.gz`
3. tried to run the patch command given in the assignment doc but it kept saying command not found, so had to install patch with `sudo yum install patch`. after that `patch -p1 < ~/purple.patch` worked
4. it modified src/py/imgops.py and created src/py/pkeep.service
5. we moved pkeep.service into etc/systemd/system
6. but then ran into issues while trying to `sudo systemctl start pkeep`. it kept saying that it failed to start pkeep fakeflickr backend
7. we opened pkeep.service to see what was inside, and we modified the user and groups to be “eric” instead of “ec2user”
8. we also tried switching around the python path for the ExecStart line, but it had no effect.
9. in the end it turns out that we needed to open tmux and stop the currently running pkeep process, and once we did that, `sudo systemctl start pkeep` worked!

We then repeated this process to set up pkeep.service on the rest of the machines, since it would be easier to figure out the workflow if we assumed that this pkeep stuff was already set up.

Lastly, we added the pkeep deployment steps to blue-stg.yml, inserted some sudo's to get around 'permission denied' errors, and then blue-stg workflow was complete!

### setting up blue-prod 
We took the blue-stg workflow as a template, and replaced STAGING with prod1, prod2, prod3 containing the address of our 3 prod machines respectively. Repeated the same workflow steps for all 3.




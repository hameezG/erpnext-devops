1- I learned that using aws cli is better than using UI, it has more features and less chance of a wrong click
2-AWS Networking Lab

I completed a hands-on AWS lab where I built a small cloud network by hand. I created a VPC with a public and a private subnet, set up route tables so only the public subnet can reach the internet, and added a security group to allow web traffic. I also hosted a static website on S3 and made a custom AMI and launch template to launch repeatable EC2 servers. I confirmed it worked by opening the instance's public IP in my browser.

What I learned: a CIDR is how you write a range of IP addresses, a subnet is a piece of the VPC that uses one of those ranges, and a subnet is public only if its route table points to an internet gateway.

3- So ErpNext has many override files that can used with docker command to lanuch each feature. This helps in making your own custom features in the app
  
4- App is running in a single availability zone. Now working on make sure it working properply then make the whole architecture work.

5. Linux users and groups

Today I finally understood how users and groups work. A user is one account (a person or a program). A group is a team of users. Every user also gets a personal group with the same name, which is why `ubuntu` shows up as both a user and a group.

I learned the commands to look around: `whoami` (my user), `groups` (my groups), `id` (both), and `getent passwd` / `getent group` (everything that exists). I also learned that `usermod` only changes things that already exist. To create something I need `adduser` or `groupadd`. And `-aG` must always be written together, or the user loses their other groups.

One thing that confused me: `hameez` is my AWS (IAM) username, but inside the server it's a separate Linux user. They're two different lists.

6. File permissions (chmod)

I used chmod at university but never really got it until today. Every file has three kinds of people: owner, group, and everyone else. Read = 4, write = 2, execute = 1, and you add them up.

The ones I'll actually use:
- `400` for SSH keys
- `600` for `.env` files
- `700` for private folders like `~/.ssh` or a home folder
- `755` for normal folders and scripts
- never `777`

I also learned that only the owner (or root) can change a file's permissions, and that chmod protects me from other users, not from root or sudo.

7. The Linux folder map and root

Everything starts from `/`. `/home` holds every user's private folder, `/etc` is settings, `/var/log` is logs, `/opt` is extra apps, `/mnt` is attached drives (my Windows D: drive in WSL). `~` means my home folder.

Root is the all-powerful user. A `$` prompt means normal user, a `#` means root, so slow down when I see it.

8. My mistake with chmod -R 777

I experimented as root and ran `chmod -R 777 /home`. It opened every user's folder to everyone, which on a real server would be a serious problem. I fixed it with:

- `chmod -R go-w /home` to remove write access for everyone but the owners
- `chmod 700 /home/*` to lock each user's folder again

Lesson: `-R` changes everything inside a folder, and Linux won't ask if I'm sure. I'll never use it with 777 again.

9. Deleting files

There's no recycle bin in the Linux terminal. `rm` deletes for good, so I check the path with `pwd` and `ls` before pressing Enter. To delete a file I need write permission on the folder that holds it, not just on the file itself. The real safety net is backups, not a bin.

10. SSM vs SSH

I connect with AWS Session Manager (`aws ssm start-session`), which uses my AWS login instead of a key file. I land as `ssm-user`, which has full sudo. So the real security is controlling who is allowed to start a session. SSH is still useful for copying files, tools like Ansible, and non-AWS servers.

11. The server crash and how I debugged it

SSM suddenly said `TargetNotConnected` and then `ConnectionLost`. The instance was Running and the IAM role was attached, so the problem was inside the server.

The cause was RAM. I was on a t3.micro with 1 GB, and ERPNext wants about 4 GB. When I ran `docker compose up`, the server ran out of memory and froze. I watched it happen live with `vmstat -t 5 | tee -a ~/monitor.log`: free memory was around 45 MB, swap was 0, and the CPU was maxed out.

How I checked from outside the frozen server: the EC2 status checks, the monitoring graphs, and the console output.

12. How I fixed it

- Moved to a bigger instance, `c7i-flex.large` (4 GB RAM). I learned I can't pick RAM freely. Each instance type is a fixed bundle, and my account only shows certain types.
- Increased the disk after seeing it at 87%, and learned that the volume change and the file system change are two separate steps (`growpart` and `resize2fs`).
- Now ERPNext is running.

13. What real production needs

In production I won't have the freedom to break things. The checks I want to put in place:

- CloudWatch alarms for memory, disk, CPU and status checks
- Scheduled EBS snapshots and database backups, and test a restore
- Size the server before deploying, not after it crashes
- Test in dev or staging, never on production
- Docker restart policies and log size limits
- Logs sent off the server so I can read them after a crash
- A short runbook for "server stopped responding"

Next step: set up the CloudWatch agent and alarms.
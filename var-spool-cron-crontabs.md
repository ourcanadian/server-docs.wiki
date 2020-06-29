Path `/var/spool/cron/crontabs...`

```bash
# Edit this file to introduce tasks to be run by cron.
# 
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
# 
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').# 
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
# 
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
# 
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
# 
# For more information see the manual pages of crontab(5) and cron(8)
# 
# m h  dom mon dow   command

0,20,40 * * * * sudo python3 /root/gartersnakes/lester.py
5,15,25,35,45,55 * * * * sudo python3 /root/gartersnakes/jean.py
2,32 * * * * sudo python3.7 /root/buycan-wiki-link/main.py
00 07 * * 1 sudo python3.7 /root/buycan-weekly/main.py provinces
00 07 * * 4 sudo python3.7 /root/buycan-weekly/main.py iso
00 07 * * 5 sudo python3.7 /root/buycan-weekly/main.py mega_topic
7,17,27,37,47,57 * * * * sudo python3.7 /root/buycan-tldr/src/main.py 
```
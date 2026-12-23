# Lab: Scenario: "Saint John": what is writing to this log file?

** Problem: ** There was a log fie that was continuosly writing too itself and is filling up disk space.

** Approach: **
I went looking for the log file. i google how to find all log files in a linux system 
sudo find / -name "bad.log"

it showed me exactly where the log file live so i cd to that dorectory 

Next, I Identified the active process. I Used lsof (list open files) to see which program currently has an open file descriptor writing to our bad.log
sudo lsof /var/log/bad.log

I found the PID then killed the process
 kill <PID>
 
Then i used the tail command to check if it was still updating 
tail /var/log/bad.log 

ran the check and passed. 

** take away: ** : find the PID of a file and kill the proccess if is consinuosly writing to itself

System Health Monitoring Script

This project contains a shell script called healthcheck.sh.
The script collects system health information and saves it into healthlog.txt.

What the script does:

Shows system date and time

Shows uptime

Shows CPU load

Shows memory usage (free -m)

Shows disk usage (df -h)

Shows top 5 memory consuming processes

Checks if nginx and ssh services are running

Logs everything into healthlog.txt with a timestamp

How to use:

Make the script executable:
chmod +x healthcheck.sh

Run the script:
./healthcheck.sh

Check the log file:
cat healthlog.txt

Files in the project:

healthcheck.sh

healthlog.txt

README file

Author: Nikhil

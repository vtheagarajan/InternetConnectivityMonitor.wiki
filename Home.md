# Internet Connectivity Monitor

## Purpose
When internet connectivity is disrupted frequently for short periods it makes it very difficult to get support from the Internet Service Provider (ISP) because everything is working by the time you get someone from the ISP on a call to troubleshoot the issue.
It is also very difficult to make the case to the ISP that they need to send someone to troubleshoot / fix the issue because they don't see any issue on their side.
Manually keeping track of all the internet blips is not convenient and does not provide enough evidence for the ISP.
The Internet Connectivity monitor was created to help with this issue.

## Current Functionality
A Python script executes in a loop and for every specified interval of time (in seconds), it will try to connect to a specified site in the internet (say google.com).  It will log every connection attempt.  When there is a connectivity failure it will capture the start time of the outage.  It will keep checking, and when connectivity is restored, it will send an email to specified email address with outage times and duration.
CSV logs also capture each outage start time, end time, and duration, and aid in quickly providing data on all outages.

## Planned Improvements
1. Send a summary every day at a specified time for the connectivity stats for the past 24 hours.
> This will help ensure that the monitor is working and did not stop silently.
2. The monitor can be executed in headless devices such as a Raspberry Pi, but checking the logs requires ssh to the machine and navigating the operating system to look for the logs.  It would be beneficial if this log was available from a web browser.
3. Packaging the solution, so that can be used by anyone, even if they are not software professionals.





    


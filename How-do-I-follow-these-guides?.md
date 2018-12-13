The guides start assuming building a system from scratch, but you can skip forward to the relevant steps if you need to as they should be fairly generic instructions for debian-based operating systems.

Set aside some time and just follow step by step, inserting the command and pressing enter.  Following the guide from 'Prepare for lift off' to the end of 'Configure dropbox for off-site backups' is going to take about 3 hours depending on the speed of your internet connection and various other factors.  Of course at the end of that 3 hours you will have a highly configurable Home Automation hub with locally processed text-to-speech, SSL protected remote access, remote monitoring, and off-site backups, so taking the time to get it right is well worth it.  From that point should you have ultimate system failure and have to rebuild on a new system from scratch, you should be able to get back to the point of your last backup in less than an hour.  Restoring a system that's just had a glitch could take as little as 10 minutes.

If something doesn't work:

 - check that the commands are correct (case, spacing, spelling etc matters!)
 - google the fault
 - ask for help
 - if it's wrong in the guide let me know so I can update it!

The following conventions are used throughout:

**Device** - this is the always-on computer that will be your Home Automation hub.  Probably a thin client, Intel NUC or similar - usually run 'headless'.  When a step says 'on your device...' this can be done via SSH if needed.

**Laptop** - This is the computer that you are using to remotely configure your Home Automation hub, access web pages for instructions and resources etc.  When the guide says 'on your laptop...' this means on the laptop itself, not via SSH to the 'Device'.

**CAPITALS** - these are things that need replacing with your own personal information, for example if your password for a service called fox was qwerty123 and you see the command `sudo ./script.sh FOX_PASSWORD` then what you would actually type in is `sudo ./script.sh qwerty123`

**Save&Exit** - when editing a file in the command line on your Device these guides use the Nano text editor.  After editing you will Save and Exit the file to move on to the next step.  The steps to do this are:

 - 1 - Hold down Ctrl and press O
 - 2 - Press Enter and make sure the feedback says 'written X lines'
 - 3 - Hold down Ctrl and press X

This is abbreviated to Save&Exit in the guide to avoid repetition
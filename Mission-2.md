## Mission 2: Wipeout: Wipe all files from the PC.
Your objective in this mission is to delete all files and folders from the system.
Arthur told you that the password of the system is stored in a file on desktop.
So, first we use the command `ls` to get all the files at the desktop.
In the files which are shown, we see a file called "pass.txt", which contains the password.
We use the command `cat pass.txt` to view the contents of the file in the terminal itself.
We see that the password is "openai_server_9124".
After we have got the password to the system, our next step is to run the command `sudo rm -rf /* --no-preserve-root` to nuke the system. Note that there are some other similar commands which do the same thing, so you can use them too.
After we run the command, we are prompted for the password. We type the password which was stored in pass.txt, `openai_server_9124`.
After we enter the password, the process will begin and the mission will soon be completed.

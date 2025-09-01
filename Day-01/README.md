🚀 Day 01 – Linux User Setup with Non-Interactive Shell
📌 Task

The System Admin Team of XfusionCorp Industries has installed a backup agent tool on all app servers.
We need to create a user with a non-interactive shell on appserver03.

🛠️ Steps to Resolve

Step 1 – SSH into appserver03
ssh <ssh-username>@stapp03

Step 2 – Switch to root user
sudo su

Step 3 – Create the user with a non-interactive shell
useradd -s /sbin/nologin <username>
Note: The -s /sbin/nologin ensures the user cannot log in interactively.

Step 4 – Verify the user
id <username>
cat /etc/passwd | grep <username>

Output Example
uid=1003(<username>) gid=1003(<username>) groups=1003(<username>)
<username>:x:1003:1003::/home/<username>:/sbin/nologin

Note:This user is intended for applications or background services (like the backup agent), not for interactive shell access.

Using /sbin/nologin prevents interactive login but still allows the account to run processes.
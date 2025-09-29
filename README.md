# Ubuntu Server Setup Basics

## Overview
Step-by-step guide for setting up a fresh Ubuntu server.

## Steps
1. Update system: `sudo apt update && sudo apt upgrade -y` <br />
- `sudo apt update` asserts your root privilege and downloads any new updates. ` && ` is simply there to string together the two commands together to be preformed sequentially `sudo apt upgrade -y` will install any waiting updates and confirms a "are you reeeeally sure you wanna do this?" prompt. You do, in fact, want to do this
2. Create a new user: `adduser username`
- Right now you are the admin/root user. For security purposes, you want to create a new account so you are not always working as admin. This is the start of a layered approach to security
3. Add sudo priviliges to your new account `sudo usermod -aG sudo username`
- This adds your new account to the Sudo Group. To make sure everything has worked up to this point, type `groups username` and you should see your new account is part of the Sudo Group
3. Switch to your newly created account `su username`
- `su` stands for "substitute user" or "switch user". We love an easy to remember command :)
4. Allow SSH through the firewall: `sudo ufw allow OpenSSH`
- We are about to enable the built in firewall, but first we want to make sure our firewall doesn't prevent us from connecting to our Ubuntu server remotely
5. Configure UFW firewall
6. Install common packages: `sudo apt install git curl vim -y`

## Notes
- Tested on Ubuntu 22.04 LTS
- For beginner-friendly setup
- This was made as a means of documenting and demonstrating what I have learned as I explore Ubuntu server. Many thanks to the greater Linux community for getting me to the point where I can contribute in my own way <3
- This is also a work in progress lol so if it trails off or ends abruptly, assume the ADHD demons got to me first >.<

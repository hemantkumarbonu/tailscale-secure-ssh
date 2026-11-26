TAILSCALE VPN (LOG IN TO A SERVER WITH SSH CLOSED)
==============================================================

PROBLEM
Normally SSH (port 22) is opened to the internet to log in to a server.
Attackers keep trying that door. The server should have NO open inbound
port, and I should still be able to log in.

SOLUTION
Tailscale: a VPN that joins my own devices in one private network.

CONCEPTS
- VPN: a private encrypted tunnel between devices over the internet
- Tailnet: my private Tailscale network. Only devices I add can join
- Tailscale IP: private address of each device, always 100.x.x.x
- Login: using a Google, GitHub or Microsoft account (no certificates)
- Devices connect OUTWARD, so no inbound firewall rule is needed

WHAT I USED
- My Windows laptop (Tailscale app)
- EC2: tailscale-server (Amazon Linux 2023, t3.micro, default VPC)
- Security group: ts-sg


STEP 1: CREATE A TAILSCALE ACCOUNT
1. tailscale.com -> Get started
2. Sign in with Google, GitHub or Microsoft
3. Choose the personal (free) plan


STEP 2: INSTALL TAILSCALE ON THE LAPTOP
1. tailscale.com/download -> Windows installer -> run it
2. Click the tray icon -> Log in -> sign in with the SAME account
Check: the tray icon says Connected and the laptop appears under
Machines in the admin console with a 100.x.x.x address.

<img width="1365" height="767" alt="Screenshot 2026-11-26 090316" src="https://github.com/user-attachments/assets/5d474138-28ca-47b6-bd13-e281ba068ff6" />



STEP 3: LAUNCH THE EC2 SERVER
1. EC2 -> Launch instance. Name: tailscale-server
2. Amazon Linux 2023, t3.micro, my key pair
3. Default VPC, Auto-assign public IP: Enable
4. New security group ts-sg with ONE rule: SSH 22 from My IP
   (temporary, only so I can install Tailscale)


STEP 4: INSTALL TAILSCALE ON THE SERVER
Connect to the server as ec2-user, then run:

   curl -fsSL https://tailscale.com/install.sh | sh
Meaning:
   curl       downloads from a web address
   -fsSL      fail quietly on errors, hide progress, show real errors,
              follow redirects
   | sh       passes the downloaded install script to sh, which runs it
Wait 1 to 2 minutes until the prompt comes back.

   sudo systemctl status tailscaled
Meaning: checks the background service. It should say active (running).
Press q to leave.


STEP 5: JOIN THE SERVER TO THE TAILNET
   sudo tailscale up
It prints a login link. Open it in the browser on the laptop, sign in
with the SAME account and click Connect.

   tailscale status
Lists all devices with their 100.x.x.x addresses (laptop and server).

   tailscale ip -4
Prints the server's own Tailscale IP. Write it down.

<img width="1365" height="767" alt="Screenshot 2026-11-26 091808" src="https://github.com/user-attachments/assets/3a3477a8-7416-4650-80cd-ed95e923d173" />



STEP 6: TEST THE TUNNEL FROM THE LAPTOP (Git Bash)
First go to the folder that contains the .pem key:
   cd ~/Desktop
   ls                          (the key file must be listed)
   chmod 400 "my-key.pem"      (only I can read it; SSH requires this)

Then:
   ping 100.x.x.x              (replies = the tunnel works)
   ssh -i "my-key.pem" ec2-user@100.x.x.x

Meaning of the ssh command:
   ssh                 log in to another computer
   -i "my-key.pem"     which key file to use
   ec2-user@100.x.x.x  user ec2-user on that Tailscale IP
Type yes if it asks about the fingerprint. Type exit to come back.

<img width="1365" height="767" alt="Screenshot 2026-11-26 093004" src="https://github.com/user-attachments/assets/13f8cabc-1b1e-45db-9322-12f99c782383" />




STEP 7: CLOSE PORT 22 (THE KEY STEP)
1. EC2 -> tailscale-server -> Security tab -> click ts-sg
2. Edit inbound rules -> Delete the SSH rule -> the list is EMPTY
3. Save rules

<img width="1365" height="767" alt="Screenshot 2026-11-26 093143" src="https://github.com/user-attachments/assets/81c6e45d-fe70-4136-91ee-ea9077285741" />



STEP 8: PROVE IT WORKS
Test A (public IP, must FAIL):
   ssh -i "my-key.pem" ec2-user@<public-ip>
It hangs and times out. Press Ctrl + C.

<img width="1365" height="767" alt="Screenshot 2026-11-26 093722" src="https://github.com/user-attachments/assets/eafc01fc-5fa3-4c97-818f-9526052fe969" />


Test B (Tailscale IP, must WORK):
   ssh -i "my-key.pem" ec2-user@100.x.x.x
I get in, even though the security group has no inbound rules.


PROBLEMS I FACED AND FIXES
1. "Identity file ... not accessible: No such file or directory" and
   "Permission denied (publickey)".
   Cause: I ran ssh from my home folder, but the .pem key was in
   another folder.
   Fix: use cd to go to the folder that has the key (or find it with
   find ~ -name "*.pem"), run chmod 400 on it, then log in again.
   Also make sure the key matches the key pair chosen at launch.

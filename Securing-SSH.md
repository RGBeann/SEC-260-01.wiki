# Securing SSH

one way to secure SSH is to block ssh into root to stop someone from gaining root access from a remote workstation. 

- To do this open the ssh config using: sudo vi /etc/ssh/sshd_config

- then type in: /PermitRootLogin to search for the correct line

- then press i to enter insert mode 

- then change it to: PermitRootLogin no

- press Esc and :wq to save and quit

now root login will be blocked on ssh

then to view the logs and show the faild login use journalctl -u sshd

## difference between /var/log/btmp and journalctl -u sshd

1. /var/log/btmp
- binary log file that records login attempts system wide not just in sshd
- good for auditing brute force attacks 

2. journalctl -u sshd
- looks at specifically the journal for sshd service
- shows accepted and denied SSH login attempts 
- good for troubleshooting SSH
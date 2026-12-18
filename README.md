# AWS Cloud Server Hardening

I launched a Debian 13 server on AWS, made it more secure, measured the improvement, and set up an alarm for brute-force attacks.

## Results
- Lynis security score: **65 → 74**
- Open ports: **22 + 5355 → only 22**
- Limited IAM user is denied access to everything else
- Brute-force alarm tested and working

## Steps
**1. Server:** EC2 (London), Debian 13, SSH only from my IP, key login only
![Server](03-server-running.png)

**2. Limited user (IAM):** can only view, start, stop or reboot one server
![Policy](06-IAM-limited-policy.png)

**3. Hardening:** no root login, no passwords, ufw firewall, fail2ban, auto updates, closed port 5355
![Ports](08-hardening-ports.png)

**4. Alarm:** CloudWatch counts failed logins and emails me
![Alarm](10-alarm-in-alarm.png)

## Tools
AWS EC2 · IAM · CloudWatch · SNS · Debian Linux · SSH · Lynis · ufw · fail2ban

## What I learned
- Check before and after
- Give only the access needed
- Use many layers of protection
- Detection matters as much as prevention

Full report: see the PDF in this repository.

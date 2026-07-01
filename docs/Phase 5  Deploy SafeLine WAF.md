# Phase 5 – Deploy SafeLine WAF

- Install SafeLine
$ curl -fsSLk https://waf.chaitin.com/release/latest/setup.sh -o setup.sh
Note: This command may not work in all VM's. If you face any error try this instead:

$ curl -fsSLk https://waf.chaitin.com/release/latest/setup.sh 
$ sudo bash setup.sh

- Access Dashboard
Open Firefox and go to: https://localhost:9443 — log in with
the credentials shown at the end of installation.

- Add DVWA Site
n the SafeLine dashboard, click 'Add Site' and configure it to protect
your DVWA site running on port 80.

- Verify WAF Protection
 Try the SQL injection from Phase 4 again. This time, SafeLine should
block it and you will see a block page instead of results.


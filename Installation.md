# Yalc Installation
The Yalc executable must simply be installed in some `$PATH` included folder.
You can find the newest version and download links in the GitHub releases:

* [GitHub - Yalc Releases](https://github.com/Henrik-Peters/Yalc/releases)

## Example installation
Yalc can be installed in this way using Bash, for example:
```bash
#!/bin/bash

# Download the binary (replace v0.1.0 with wanted version)
wget https://github.com/Henrik-Peters/Yalc/releases/download/v0.1.0/yalc-0.1.0-linux-x86_64 -O yalc

# Set permissions on the executable
chmod 755 yalc

# Move the executable to the install path
sudo mv yalc /usr/local/bin

# Verify the installation
yalc version

# Optional: Add cronjob to execute yalc every 15min and forward the output to a log file
(crontab -l 2>/dev/null; echo "*/15 * * * * /usr/local/bin/yalc >> /var/log/yalc.log 2>&1") | crontab -

# Optional: Add cronjob to the root crontab and execute as root
echo "*/15 * * * * root /usr/local/bin/yalc >> /var/log/yalc.log 2>&1" | sudo tee -a /etc/crontab > /dev/null
```
# Auto Tor IP Changer

Auto Tor IP Changer is a Python-based automation tool designed to change your IP address automatically at specified time intervals using the Tor network. It allows you to maintain dynamic anonymity while scraping data, performing penetration tests, or routing traffic through secure, rotating proxies.

## Features
- **Automated IP Rotation:** Change your public IP address automatically based on a custom interval.
- **Infinite Loop Mode:** Run the dynamic IP shifting non-stop until manually closed.
- **Global Terminal Access:** Quick terminal binding so you can call the tool from anywhere by simply typing `aut`.
- **Automatic Configuration:** Handles the environment setup and dependency installations out of the box.

---

## Requirements

Before running the tool, ensure your Linux environment (highly recommended for Kali Linux, Parrot OS, or Debian/Ubuntu) has the following prerequisites:

- Python 3.x
- `tor` service
- `requests` python package with SOCKS support

The installation script handles most of this, but you can manually verify them by running:
```bash
sudo apt-get update && sudo apt-get install tor python3-pip -y
pip3 install requests[socks]
      
      
      
      
      Installation step 
      git clone https://github.com/hackerreddy15-tech/ip_changer.git
      cd Auto_Tor_IP_changer
      python3 install.py

     
     
     
      Configuration Steps:
Set the Time Interval: The tool will prompt you to type the delay (in seconds) between each IP rotation (e.g., 10 or 30).
Set Loop Count: Enter how many times you want the IP to change. Type 0 for an infinite loop change.
Configure Your Application/Browser: To route your system's or browser's traffic through the rotating IP, set your network/browser proxy settings to:
SOCKS Host: 127.0.0.1
Port: 9050
To stop the tool at any time, simply press Ctrl + C in your terminal.







Disclaimer
This tool is created strictly for educational purposes, authorized security testing, and privacy maintenance. The author is not responsible for any misuse, damage, or illegal activities caused by this tool
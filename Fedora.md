# Fedora Week Forever

- Fedora Workstation 44 amd64

## WLAN Sharing

- Did not work, WEP only
  - Sharing
    - Ubuntu 26.04
      - amd64
      - Asahi arm64
  - Connecting
    - iPad
    - iPhone
    - macOS
    - (only connecting Linux to WEP works)
- Works
  - Sharing
    - Fedora Gnome Workstation 44 amd64
      - WPA by default
      - Network controller: Intel Corporation 300/C240 Series Chipset Family CNVi Wi-Fi (rev 10)
  - Connecting
    - iPad
    - iPhone
    - macOS
    - Linux, etc

## Firewall

Enable and Start Firewall
```
sudo systemctl enable --now firewalld
```
Status of Firewall
```
sudo firewall-cmd --state
```
Temporary Start Firewall
```
sudo systemctl start firewalld
```
Temporary Stop Firewall
```
sudo systemctl start firewalld
```
Install Firewall GUI for Gnome
```
sudo dnf install firewall-config
```
Install Firewall GUI for KDE as part of KDE Settings
```
sudo dnf install kcm-firewall
```
Install OpenSnitch Per-App Firewall (similar to macOS Little Snitch)
```
sudo dnf install opensnitch opensnitch-ui
```

## Hostname

Show Hostname
```
hostnamectl
```
New Hostname
```
sudo hostnamectl set-hostname NEW-NAME --static
```


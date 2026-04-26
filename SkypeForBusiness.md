# Skype for Business

## a) tel.red

- https://web.archive.org/web/20230414224923/https://tel.red/
- https://catalog.redhat.com/en/software/applications/detail/200377

## b) qemu

https://panther.kapsi.fi/posts/2017-09-09_skype_for_business

## b) Install Pidgin SIPE

Ubuntu, Debian, Linux Mint:
```
sudo apt update
sudo apt install pidgin-sipe
```
Fedora:
``` 
sudo dnf install pidgin-sipe
```
Arch Linux:
```
sudo pacman -S pidgin-sipe
```
### Setup Pidgin

Kun asennus on valmis, toimi seuraavasti:

1.  Start **Pidgin**.
2.  From top menu select **Accounts** -> **Manage Accounts**
3.  Click **Add...**
4.  Select **Protocol**-dropdown **Office 365 / Skype for Business** or **SIPE**).
5.  Add login details:
    * **Username:** Your email (for example: `firstname.lastname@company.com`).
    * **Login:** Your email, sometimes requires style `DOMAIN\username`.
    * **Password:** Your password

### If no connection (Advanced Settings)

Sometimes company networks required additional settings. At Account Settings go to **Advanced**-tab:

* **Server:port:** If automatic search does not work, add here server address (for example: `sipdir.online.lync.com:443` at MS365 -environments).
* **Connection type:** Try to change between `Auto`, `SSL/TLS` or `SOAP`, if connection fails.
* **User Agent:** Sometimes server denies connection, if User Agent is not set. You can try to add here for example: `UCCAPI/16.0.4351.1000 OC/16.0.4351.1000`.

### Important note to MS365 users

If your organization uses **multi factor authentication (MFA)**, SIPE does not necessarily support it directly.
In that case, you may need to create separate **App Password** at Microsoft account settings, so that login works.

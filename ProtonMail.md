[Email](Email)

[SelfHosting](SelfHosting)

## Show HN: Proton Drive for Linux

- https://oss.lsantos.dev/proton-drive-linux-fs/
- https://news.ycombinator.com/item?id=50003545

## Proton Meet

- https://proton.me/business/blog/introducing-proton-meet
- https://news.ycombinator.com/item?id=47585886

## Proton Mail Helped FBI Unmask Anonymous 'Stop Cop City' Protester

- https://www.404media.co/proton-mail-helped-fbi-unmask-anonymous-stop-cop-city-protestor/
- https://news.ycombinator.com/item?id=47267628

## 2026-02-18 Problems with sending email from ProtonMail

When sending email from ProtonMail to some companies,
they reveice email as attachment and unable to open email.
That is why I have changed to use Google Workplace,
so that companies can receive email I send.
I use PGP keys saved from ProtonMail to open encrypted email.

## Proton is moving most of its physical infrastructure out of Switzerland

- https://old.reddit.com/r/ProtonMail/comments/1m8n3yv/proton_is_moving_most_of_its_physical/
- https://news.ycombinator.com/item?id=44710813
- https://news.ycombinator.com/item?id=44657556

## Lumo: Privacy-first AI assistant

- https://proton.me/blog/lumo-ai
- https://news.ycombinator.com/item?id=44657556

## Wishes to Proton

2024-08-23, in progress, trying to find status of these.

DONE:

- [X] Web mostly translated to Finnish, I participated to translating
- [X] Exported email .eml organizer
  - https://github.com/ProtonMail/proton-mail-export/issues/7
  - https://pypi.org/project/proton-mail-export-organizer/

TODO:

- [ ] Are apps translated to Finnish?
- [ ] Sending email from Proton to Google Workplace, are email and attachments readable at Google Workplace? (Previously, some Google Workplace users could not see text and attachments content)
- [ ] Do apps work at tablet at landscape mode?
- [ ] Could Android Mail enable issues? https://github.com/ProtonMail/android-mail
- ProtonMail Bridge:
  - [ ] Is it possible to use ThunderBird/BetterBird PGP/GPG before sending to Bridge? (Previously, plain text was going to ProtonMail Bridge, and Proton encrypting at server)
  - [ ] When moving emails from Proton server to ThunderBird/BetterBird local folder, is moving possible? Or does ProtonMail only let copy emails, but not delete via IMAP, requiring to use web interface to delete all email, requiring many clicks? Same problem is at Gmail. https://github.com/ProtonMail/proton-bridge/issues/434
  - [ ] Is Proton modifying emails that are moved via Bridge? (Previously email IDs were modified, causing duplicate emails) https://github.com/ProtonMail/proton-bridge/issues/26
- Export email to .eml files:
  - [ ] Is Proton modifying emails? https://github.com/ProtonMail/proton-mail-export/issues/8

## Proton Bridge ARM64

https://github.com/ProtonMail/proton-bridge/issues/398#issuecomment-1776216668

start.sh
```
export LD_LIBRARY_PATH=~/Downloads/protonbridge/lib:$LD_LIBRARY_PATH

./bridge --cli

help

login

info
```


***

Related https://github.com/ProtonMail/WebClients/issues/322#issuecomment-1670196456

# Testing ProtonMail Finnish translations

1. Newest Ubuntu/Linux Mint/Debian/WSL. Note: You need at least 4 GB RAM free for running Protonmail frontend. If there is not enough RAM, running Protonmail frontend will stop to error. Running when booted into Ubuntu 22.10 amd64 did work, but not running when booted into Qubes OS Debian PVM.

2. Install Volta node version manager like described at: https://docs.volta.sh/guide/getting-started

3. Create directory repos
```
mkdir repos
```

4. Change to directory repos
```
cd repos
```

5. Install git and build-essential
```
sudo apt -y install git build-essential
```

6. Install node
```
volta install node@18
```

7. Install yarn package manager, info from https://github.com/ProtonMail/WebClients/issues/281
```
npm -g install yarn
```

8. At https://crowdin.com/project/protonmail/fi Click: 1 Mail / Proton Mail Web Application / File / **Download**. Note: **Click Download. Do NOT click Export XLIFF !!!** It downloads `webapp.xcliff` file, save it to `~/repos/`, convert it to JSON with newest translation converter https://github.com/ProtonMail/WebClients/issues/285#issuecomment-1422801160
```
git clone https://github.com/dhoko/xliff-to-JSON-ttag

cd xliff-to-JSON-ttag

sudo apt -y install python3-pip

pip3 install pip --user --upgrade

pip3 install -r requirements.txt --user

python3 convert.py --input ../webapp.xliff --output ../fi_FI.json --locale fi_FI

cd ..
```

9. Clone ProtonMail WebClients
```
git clone https://github.com/ProtonMail/WebClients.git
```

10. Change to directory WebClients
```
cd WebClients
```
11. Edit list of locales
```
nano -c applications/mail/locales/config/locales.json
```
12. Above en_US add:
```
"fi_FI": "Finnish",
```
Save and exit: `Ctrl-o Enter Ctrl-x`

13. Copy ProtonMail translation to it's directory:
```
cp ../fi_FI.json applications/mail/locales/
```

14. Info from https://github.com/ProtonMail/WebClients . Install all dependencies for the entire monorepo & symlink local dependents to one another:
```
yarn install
```

15. Run web clients by running proton-<package-name> . Example: proton mail web client
```
NODE_ENV=development yarn workspace proton-mail start
```

16. Login with your ProtonMail username, password, 2FA etc with webbrowser at: http://localhost:8080/



***


# Old translation info below, ignore

7. Install yarn package manager and ttag-cli translation converter, info from https://github.com/ProtonMail/WebClients/issues/281
```
npm -g install yarn ttag-cli
```

8. At https://crowdin.com/project/protonmail/fi Click: 1 Mail / Proton Mail Web Application.Pot / [...] / Download. It downloads `webapp-fi.po` file, save it to `~/repos/`, convert it to JSON:
```
npx ttag po2json webapp-fi.po --format=compact -p > fi_FI.json
```

***

# How to login

From ZeroTricks from
- https://github.com/ProtonMail/WebClients/issues/304#issuecomment-1613650919
- https://github.com/ProtonMail/WebClients/issues/322#issuecomment-1613666913

So, I have been playing around to see which configurations currently work and which don't, regarding captcha, 'unsupported browser' and CORS errors. Follow steps below to successfully login:

### Development environment

Make sure that you have a development environment set up as described [here](https://github.com/ProtonMail/WebClients). I run this in a [docker container](https://github.com/ZeroTricks/Proton-WebClients/blob/main/docker-compose.yml) with:

```
docker compose run proton-dev yarn install #initial run
docker compose up proton-drive-dev 
```

### Access

**Webaccess only works via `http://127.0.0.1` or `https://somedomainyouown`** . You can put an nginx proxy or something similar in front of the app that deals with certificates and the such.

#### Urls that don't work:

* IPs other than 127.0.0.1, ie `http://172.17.0.1` → unsupported browser
  Circumvent this by tunneling to 127.0.0.1:80 with socat, ssh tunnel, docker port,... so you can access 127.0.0.1 in browser

* `http://somehost` → unsupported browser

* `http://localhost` →  Captcha shows with warning about localhost, spins forever

As seen in screenshots in above.

The `unsupported browser` errors might have to do with the client packages for cryptography and storage not being available on http. You may try your luck with [adding fallback packages](https://webpack.js.org/configuration/resolve/#resolvefallback) to /packages/pack/webpack.config.js (or to the specific app's webpack.config.js). (I was sure at one point i needed this for 127.0.0.1 too but now i run it without any changes. Most fallback packages should be available as yarn installed them earlier).

### Captcha

A wrong api url and cross-domain blocking policies will prevent loading the captcha iframe. You can circumvent this by solving the captcha in a separate tab and manually passing the security token. Try something like this:

* Hardcode the api url by returning `mail-api.proton.me`  in [/packages/shared/lib/helpers/url.ts](https://github.com/ProtonMail/WebClients/blob/main/packages/shared/lib/helpers/url.ts#L187), like [this](https://github.com/ZeroTricks/Proton-WebClients/blob/811669b44954d9873808fb1f4ccf30975dbeffd2/packages/shared/lib/helpers/url.ts#L190)

* Open `http://127.0.0.1` or `https://thedomainyouown` in your browser

* Log in

* The human verification popup is show, with an empty iframe

* Click 'Open site in new window' or find the iframe source in your devtools (it looks like this: `https://mail-api.proton.me/core/v4/captcha?Token=...`) and open it in a new tab.

* If you run your app on a non-default port (80, 443) and it was added to this link, remove it

* BEFORE solving the captcha, run the following code in the devtools of the captcha's page. (If you don't know what it does, don't do it.)


```
window.addEventListener('message', ({data: {token}}) => {
  if(!token)
    return;
    const code = `//Run in main tab devtools:
    \nwindow.dispatchEvent(new MessageEvent("message", {
       origin: '${window.origin}'.replace(/^https?:/, location.protocol),
       source: $('iframe').contentWindow ,
       data: {
         type: 'pm_captcha',
         token: "${token}"
       }
  }))`;
  console.log(code);
  alert(code);
  },
  false);
```

* Solve the captcha and copy the generated code from alert or devtools

* Run the generated code in the main tab

* Enter 2FA if it is enabled

* You're logged in!


It's a cumbersome process, maybe someone knows an easier way around this. Opening the captcha page in a popup and listening for the token is afaik not possible due to the same-origin policy again. At least if you stay logged in you won't have to enter the captcha every time.

Tested with proton-mail and proton-drive. All my changes were done [in this fork](https://github.com/ProtonMail/WebClients/compare/main...ZeroTricks:Proton-WebClients:main).

Extra note: CORS errors will prevent proton-drive over https to do any file operations (up/download, preview....). Not sure if this is a bug or not. Up/downloads work as intended on `http://127.0.0.1`

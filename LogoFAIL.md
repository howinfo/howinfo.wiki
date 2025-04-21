## In English

LogoFAIL can change boot logo of Windows and Linux computers.

It could help to install old BIOS again. Or install newest fixed BIOS, when available.

It could help that:

a) At BIOS menu disable Boot Logo or disable Splash Screen

b) Install old BIOS again

c) Install newest fixed BIOS, when available

https://en.wikipedia.org/wiki/LogoFAIL

https://arstechnica.com/security/2023/12/just-about-every-windows-and-linux-device-vulnerable-to-new-logofail-firmware-attack/

https://www.csoonline.com/article/1253397/logofail-attack-can-inject-malware-in-the-firmware-of-many-computers.html

https://www.tomshardware.com/pc-components/motherboards/logofail-exploit-bypasses-hardware-and-software-security-measures-and-is-nearly-impossible-to-detect-or-remove

https://www.kaspersky.com/blog/logofail-uefi-vulnerabilities/50160/

2023-12-06 https://www.tomshardware.com/pc-components/motherboards/logofail-exploit-bypasses-hardware-and-software-security-measures-and-is-nearly-impossible-to-detect-or-remove

### The State of New BIOS Rollouts

2024-04-10 https://www.tomshardware.com/pc-components/motherboards/amd-motherboard-partners-start-rolling-out-bios-updates-with-logofail-fix

Lenovo has not yet released the [latest UEFI for ThinkCentre M70t, M70s, M80t, M80s, M90t, M90s](https://support.lenovo.com/fi/fi/downloads/ds545436-flash-bios-update-thinkcentre-m70t-m70s-m80t-m80s-m90t-m90s) that includes the LogoFAIL patch. Some OEMs, such as [Dell](https://www.tomshardware.com/tag/dell), do not allow UEFI logos to be changed (the images are protected by Image Boot Guard). Mac systems, even older units with Intel CPUs, have logo images hard-coded into the UEFI and are therefore protected from the LogoFAIL exploit.

Subsequently, motherboard vendors need to proactively release BIOS updates once the respective IBVs include the latest patch. The 'b' variant addresses the LogoFAIL exploit, but the new AGESA version 1.2.0.c also addresses [the Zenbleed vulnerability](https://www.tomshardware.com/news/zenbleed-bug-allows-data-theft-from-amds-zen-2-processors-patches-released) (discovered July 2023). Therefore, Gigabyte will need to roll out another BIOS update with the latest firmware for its AM4 platform as well as BIOS updates for its x670 motherboards.

## Suomeksi

LogoFAIL voi muuttaa Windows tai Linux koneen käynnystymis logoa.

Voi auttaa että:

a) BIOS valikoista voi poistaa käytöstä (disable) että ei ole käynnistys logoa (Boot Logo) tai käynnistys näkyymää (Splash Screen)

b) Asentaa vanhan BIOSin uudelleen

c) Asentaa uusimman korjatun BIOSin, jos on saatavilla

https://hopeinenomena.fi/viewtopic.php?t=292460

## Fujitsu Esprimo P3521

EN: Install BIOS again. Use BIOS EXE installer to install .BUP file.

FI: Asenna uudelleen BIOS. Käytä BIOS EXE asennusohjelmaa asentamaan .BUP tiedosto.

1. [FTS_FlashBIOSUpdateDeskFlashInstant_610109B_1038806.EXE](https://howinfo.github.io/LogoFAIL/FTS_FlashBIOSUpdateDeskFlashInstant_610109B_1038806.EXE)
2. [FTS_FlashBIOSUpdateDeskFlash_600102_1055114.BUP](https://howinfo.github.io/LogoFAIL/FTS_FlashBIOSUpdateDeskFlash_600102_1055114.BUP)

EN: Source files pages.

FI: Lähde tiedostot sivut.

1. EXE: https://support.ts.fujitsu.com/IndexDownload.asp?SoftwareGuid=62C0E577-4D6E-466F-A318-F2883DB69EBD
2. BUP: https://support.ts.fujitsu.com/IndexDownload.asp?SoftwareGuid=F8E443AA-2687-488C-B0C3-19C9D26FBA4F

## From year 2019 old unofficial way to change logo that is at BIOS file

EN: This unofficial way from year 2019, from XDA forums. Not recommended. Can cause computer to not work at all anymore.

FI: Vuodelta 2019 vanha epävirallinen tapa muuttaa logoa joka on BIOS tiedostossa. Ei kannata käyttää. Voi aiheuttaa sen että kone ei toimi enää ollenkaan.

Source: https://www.reddit.com/r/MSI_Gaming/comments/ctw8wa/how_to_change_bios_splash_screen_boot_logo_on_msi/

Asus and Gigabyte board have that feature to disable boot logo through motherboard software but not for MSI Board.

Changing logo could work with some BIOS version for:
- B450 Mortar
- MSI MAG B560 Tomakawk Wifi
- B450 Tomahawk max

1. Acquire "AMI ChangeLogo Tool v5.0.0.2" [ChangeLogo_v5.exe](https://howinfo.github.io/LogoFAIL/ChangeLogo_v5.exe)
2. Acquire the BIOS to modify. I used E7B89AMS.1A3.
3. Extract and rename the BIOS to E7B89AMS.ROM
4. Run ChangeLogo_v5.exe
5. Click "Load Image"
6. Select E7B89AMS.ROM
7. Click "Browse" below "Save Logo"
8. Select your new boot logo, It *must* be JPEG no bigger than 800x600.
9. Click "Replace Logo"
10. Under "Available Images" select MyOemLogo1
11. Repeat steps 7, 8 & 9
12. Click "Save Image As" and provide the original filename for your modded BIOS. In this case, I used E7B89AMS.1A3
13. Flash the modded BIOS as you usually would.

I highly sugest having a recovery USB with your non-modded ROM available, so that you can recover in the case of an issue.


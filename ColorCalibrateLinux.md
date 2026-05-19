[PhotoGIMP](PhotoGIMP)

# Color Calibrate Linux and Gimp

Color calibrating on Linux is a bit more "hands-on" than on Windows or macOS,
but once you get the workflow down, it's incredibly precise.
Because Linux handles color management through various layers
(the kernel, the display server, and the application), you need a consistent pipeline.
 
## 1. The Hardware: You Need a Colorimeter

Software-only "calibration" (using your eyes) is notoriously unreliable
because your brain constantly compensates for color shifts.
To get professional results, you’ll need a device like a Calibrite Display or a Datacolor Spyder.

## 2. The Software: DisplayCAL

While GNOME and KDE have built-in color settings, DisplayCAL is
the gold standard for Linux. It’s a powerful GUI for ArgyllCMS.

Installation: Most distros have it in their repos, or you can get it via Flatpak:
```
flatpak install flathub net.displaycal.DisplayCAL
```

The Process:

1. Plug in your colorimeter.

2. Set your monitor to "Factory Defaults."

3. In DisplayCAL, set your Whitepoint (usually 6500K) and Tone Curve (usually sRGB or Gamma 2.2).

4. Run the calibration. This will generate an .icc or .icm profile.

5. Install the profile: DisplayCAL will offer to install it for you, which loads the calibration into your Video LUT (Look-Up Table).

## 3. Configuring GIMP

Even if your system looks correct, GIMP needs to be told how to use that specific profile to ensure what you see on the canvas is accurate.

### Step-by-Step GIMP Setup:

1.  Open GIMP and go to **Edit > Preferences**.
2.  Navigate to the **Color Management** tab.
3.  Set "Image bypass" to **Color managed display**.
4.  **Monitor Profile:** If you installed your profile system-wide, check the box **Try to use system monitor profile**. If that doesn't work, manually select your `.icc` file.
5.  **Rendering Intent:** Set this to **Relative Colorimetric**. This is the standard for photography as it preserves colors that are within the displayable range.

| Setting | Recommended Value |
| :--- | :--- |
| **Mode of operation** | Color managed display |
| **Monitor profile** | Your custom `.icc` file |
| **Display rendering intent** | Relative colorimetric |
| **Use Black Point Compensation** | Yes |

## 4. Verifying the Calibration

To make sure everything is working, you can use the "Blink" test.
In GIMP's color management settings, toggle the "Mark out of gamut colors" option.
If you see areas of your image flashing, GIMP is correctly identifying colors
your monitor can't actually display based on your new profile.

### Common Pitfalls

* **Wayland vs. X11:** If you are on Wayland (common in newer Ubuntu/Fedora versions), color management is still evolving. You may need to import your ICC profile directly into the **Settings > Color** menu of your desktop environment rather than relying on DisplayCAL to load it.
* **Brightness:** Always calibrate in the lighting conditions you usually work in. If you turn on a bright lamp, your calibration will "feel" off.

## LibreOffice Splash Screen fix

Someone wrote:

I had trouble with Libreoffice getting stuck on the splash screen. After doing some research, I found a fix. If you have the same issue, kill the process (or restart) and enter this into the terminal:

```
SAL_DISABLE_OPENCL=1 soffice
```
- Website: https://linux.abortretry.fail

From xet7:

You have the smallest, lightest, simplest, hackable, educational distro? The best ever?
Do you have public repo somewhere?
I would like to use it at all my devices, contribute to it, and port to all CPUs.

From distro creator, as reply to xet7:

I’ve been slowly working on the package management system for POL, and I think I may actually start trying to make POL into a Pi-first/SBC-first distribution. Why? Because SystemD causes serious delays on smaller SBCs due to its rather heavy I/O. If you ever use single-core ARM or RISC-V with Debian/Ubuntu systemd is actually one of the major slow downs. POL has little advantage over say Slackware or Arch in the Desktop Linux world, but it may have significant advantages in the SBC space. I don’t intend to fully drop AMD64 (RockPiX is AMD64), but I think it will be less of a priority.

For those unaware, POL is the simplest, most minimal possible, self-hosting, understandable/hackable Linux distribution by design. It uses Felker’s init, POSIX shell scripts, mdev, and a musl toolchain. The package manager is being written in POSIX shell (for hackability) with a scheme reminiscent of CRUX. There is full separation of “base” and user installed stuff by having all user-installed packages defaulting to /usr/local, including logging and init, which means you can have a read-only root if you choose.

The system I have working is definitely smaller and lighter than Devuan. It’s more similar to Alpine, but still simpler and lighter than Alpine. The primary exception to both would be that the kernel config is larger to avoid initrd. Do you sacrifice a small amount of RAM after boot up for the sake of speed and simplicity.

Regarding your final question Alpine or Void would be the current smallest SBC distros. Mine is still smaller. The other thing is POL has the purpose of being hackable and educational. So, when I say that most custom stuff is Shell scripts… I mean it. I really want new comers to be able to learn and tinker and grow and customize.

It’s still being worked on. Heavily. The barest of bare and roughest of rough builds is available from https://linux.abortretry.fail/

That’s an old build and not really reflective of the current status, but it does work.

Once I get the shell library finished and package manager fully sorted, it’ll pick up speed. I first had to automate the build process and get dynamic linking sorted with musl (as musl is more of a static libc).

The next few things are going to be:

1. Hammering out base and carving that package list in stone.
2. Creating automated builds of each target.
3. Figuring out a community repo setup of some kind.

xet7, if you’re serious about helping out, I will definitely get you repo access when I’m ready to have contributors. One thing I would note is that this won’t be a fully open dev process. I plan to have a small core of people with aligned vision be those working on “base”. I want to avoid the SuSE and Debian committee issues and infighting. People don’t have to agree on everything, but they do need to agree on what is being built.
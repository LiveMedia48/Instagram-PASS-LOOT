# Live Media Entertainment
### Don't copy this code without give me the credits, nerd! 
Instashell is an Shell Script to perform multi-threaded brute force attack against Instagram, this script can bypass login limiting and it can test infinite number of passwords with a rate of +400 passwords/min using 20 threads.

## Legal disclaimer:
Usage of InstaShell for attacking targets without prior mutual consent is illegal. It's the end user's responsibility to obey all applicable local, state and federal laws. Developers assume no liability and are not responsible for any misuse or damage caused by this program 


### Features
- Multi-thread (400 pass/min, 20 threads)
- Save/Resume sessions
- Anonymous attack through TOR
- Check valid usernames
- Default password list (best +39k 8 letters)
- Check and Install all dependencies

### Usage:
```
git clone https://github.com/LiveMedia48/Instagram-PASS-LOOT/instashell
cd instashell
chmod +x instashell.sh
service tor start
sudo ./instashell.sh
```

### Install requirements (Curl, Tor, Openssl):

```
chmod +x install.sh
sudo ./install.sh
```

### How it works?

Script uses an Android ApkSignature to perform authentication in addition using TOR and rotating the ip address to avoid blocking. 
The script uses Instagram-py algorithm, see the project at: https://github.com/live-media-entertainment/instagram-py

## Clone with Live Media banner

To show the Live Media banner first and then Git's real clone progress, run:

```bash
curl -fsSL https://raw.githubusercontent.com/LiveMedia48/LiveMedia48-Template/main/clone-live-media.sh | bash -s -- https://github.com/LiveMedia48/REPOSITORY.git
```

Replace `REPOSITORY` with this project's name. Works in Kali Linux and Termux. This one-shot command does not install anything or change shell/system settings; it runs only the requested clone.

## LiveMedia48 clone banner (optional)

In Zsh, run:

```bash
bash install.sh
source ~/.zshrc
```

Then use the normal Git command, for example:

```bash
git clone https://github.com/LiveMedia48/Free-Ai-Toolkit.git
```

The Kali-style FIGlet banner appears only for GitHub clone URLs under the `LiveMedia48` account. Other Git commands and other repositories are unchanged. The installer adds a user-level Zsh configuration and stores its files under `~/.local/share/livemedia48-clone-banner`. The Standard font is bundled; no `figlet` package is required. To uninstall, remove the marked block from `~/.zshrc` and delete that data directory.

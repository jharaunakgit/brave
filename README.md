# A Tiny Dispute Between Brave and KeePass That Raised Alarms

Brave can be difficult to deal with for new users. I say so because Linux users have diverse options to install Brave on their systems. But something strange happened with me a few days back. It was a weekend, and I was having a great day until a dreadful message appeared on my desktop that said: "Failed to update Brave". 

Now, the question was how that happened. Then, I started looking for answers, since I had installed Brave a long time back (more than 1 year ago) and I had no idea how something went wrong, since Brave was running fine until then. Additionally, KeePassXC also started to raise alarms once I reinstalled Brave.  However, after installation, Brave started to misbehave with KeePassXC. That never happened previously. Then, I stumbled upon the fact (eureka!) that Brave was installed from Flatpak and KeePassXC was also from the same source. 

Then, I recalled that Flatpak can be difficult to deal with when it comes to making some software work together in tandem. So, then I removed brave again, and reinstalled it from apt. This time, the steps I used were the same ones I had gone through a year ago, and I made sure that nothing was mistyped in the terminal(to avoid any unnecessary stress). 

Here, I present to you the steps that I used for the installation from apt and then the steps to sync KeePass with Brave. 

**1. Update your package list**
```bash
sudo apt update
```
**2. Install the required package**
```bash
sudo apt install curl
```
**3. Add Brave's signing key**
```bash
sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg \
https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
```
**4. Add the Brave repository**

Brave now recommends using a .sources file:
```bash
sudo curl -fsSLo /etc/apt/sources.list.d/brave-browser-release.sources \
https://brave-browser-apt-release.s3.brave.com/brave-browser.sources
```
**5. Update APT**
```bash
sudo apt update
```
**6. Install Brave**
```bash
sudo apt install brave-browser
```
**7. Launch Brave**

From the terminal:
```bash
brave-browser
```

Now, considering the fact that KeePassXC is installed on your PC. You need to follow the followign steps to make KeePassXC work with Brave.

**1. Install the KeePassXC-Browser extension**

Open the Chrome Web Store in Brave and install the KeePassXC-Browser extension.

**2. Enable browser integration in KeePassXC**
* Open KeePassXC.
* Go to Tools → Settings → Browser Integration.
* Check Enable browser integration.
* Check Brave in the list of supported browsers.
* Click OK.

**3. Open your password database**

Open (or create) your .kdbx database and unlock it.

**4. Connect Brave**
* Click the KeePassXC-Browser extension icon in Brave.
* Choose Connect.
* KeePassXC will display a pairing dialog.
* Click Save and allow access (or the equivalent confirmation button).

The extension is now linked to your database.

**5. Test autofill**

Visit a website with saved credentials.

The extension should detect matching entries.

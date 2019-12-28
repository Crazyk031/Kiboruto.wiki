# Amnesionic Whirlpool GUI

If your looking to interact with your Whirlpool CLI via the GUI in a very private & Incognito way you can install a temporary GUI that gets wiped on shutdown.

1. Download [TAILS USB ISO](https://tails.boum.org/install/download/index.en.html)

2. Etch to USB via [belenaEtcher](https://www.balena.io/etcher/)

3. Open Terminal

4. Pull Whirlpool GUI from repo: `wget https://github.com/Samourai-Wallet/whirlpool-gui/releases/download/0.9.1/whirlpool-gui.0.9.1.AppImage`

5. Make Whirlpool GUI executable: `chmod +x whirlpool-gui.0.9.1.AppImage`

6. LAUNCH: `./whirlpool-gui.0.9.1.AppImage`

7. Choose "Connect to remote CLI"

8. Input your remote CLI's IP address: `http://192.168.X.XXX`

9. Keep Port 8899

10. Paste API pairing key from CLI

11. Hit "Connect" 

12. Enter Samourai Wallet passphrase

13. Deposit & manage your mixes! 

14. On shutdown everything is wiped via TAILS amnesionic state ;) 

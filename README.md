# AveLynx Browser for Linux

This is the Linux version of the AveLynx Browser. It opens the AveLynx web apps.

This page holds the installer only. It does not hold the source code.

## What you need
- Ubuntu 24.04 (64-bit). Other systems have not been tested.
- A desktop session (not a text-only terminal).
- An administrator password, to install.

## Download
Go to the **Releases** page of this repository. Download these two files:
- `avelynx-browser_0.1.0_amd64.deb` (the installer, about 30 MB)
- `avelynx-browser_0.1.0_amd64.deb.sha256` (its checksum)

## Check the download (recommended)
Open a terminal in the folder with the two files and run:

```
sha256sum -c avelynx-browser_0.1.0_amd64.deb.sha256
```

It should print `avelynx-browser_0.1.0_amd64.deb: OK`. If it does not, delete the files and download them again.

## Install
```
sudo apt install ./avelynx-browser_0.1.0_amd64.deb
```

Then open **AveLynx Browser** from your applications menu.

The installer:
- puts the browser in `/opt/avelynx-browser`;
- adds one security rule file (`/etc/apparmor.d/avelynx-browser`) so the browser's page sandbox can run on Ubuntu 24.04. The sandbox stays on;
- adds a menu entry and an icon.

It does not make this your default browser. It does not change any other setting.

## Remove
```
sudo apt remove avelynx-browser
```

Your browser data stays in your home folder (`~/.local/share/avelynx-browser-linux`). Delete that folder yourself if you also want your sign-ins and profiles gone.

## What this version cannot do yet
The Linux version has fewer features than the Windows version:
- Video calls do not work.
- Passkeys do not work.
- The Tools panel is not there yet.
- You cannot remove a profile once you have added it.
- There is no Top 10 view.

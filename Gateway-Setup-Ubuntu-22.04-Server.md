# Software for edge gateways

**Notes:**

We're storing scripts/configuration for edge gateways in the [miscellaneous](https://github.com/FLARE-forecast/miscellaneous) repo.

We're storing an encrypted [pwsafe](https://pwsafe.org/)-compatible file with various keys/configuration files in a private [Google drive folder](https://drive.google.com/drive/folders/1sSO4UIZR0fnqKW-99Tr79nsCv9WY4aa6). Or contact Zehua for this.

**Workflow Overview:**

- **Part 1 (On-Site Technician):** Install Ubuntu Server (including static IP setup on `eno1`/`eno2`), set up SSH, then run the bootstrap script to upgrade packages, install gateway tools, and start Nebula before handoff.
- **Part 2 (Remote Maintainer):** Connect via Nebula SSH and complete all remaining OS, networking, VPN, FTP, and LoRa configuration remotely.

---

# Part 1: On-Site Technician Setup (OS, SSH, and Nebula)

Complete this section on-site so the gateway is reachable over Nebula. Once the **Handoff Checklist** at the end of Part 1 is complete, hand the device over for remote configuration.

> **Keyboard Tips for Ubuntu Server (No Mouse):**
>
> - Use the **`↑` / `↓` / `←` / `→` arrow keys** to move between options.
> - Press **`Space`** to check or uncheck a box (`[X]`).
> - Press **`Enter`** to select a button (such as **Done**, **Continue**, or **Save**).
> - **Password typing in Linux:** When typing a password in the black terminal screen, **nothing will appear on screen (no dots or stars)**. This is normal — just type your password and press **`Enter`**.

---

## Operating System Installation - Fitlet2

**Target OS:** Ubuntu Server 22.04 (64-bit)

### What You Will Need

1. A computer with the [Ubuntu Server 22.04 ISO image](https://releases.ubuntu.com/jammy/ubuntu-22.04.5-live-server-amd64.iso) downloaded.
2. A USB flash drive with **4GB or more** space (all existing data on this USB drive will be erased).
3. Software to write ("burn") the ISO image to the USB drive — e.g., [balenaEtcher](https://etcher.balena.io/) (graphical tool for Windows/macOS/Linux), or [`dd` on macOS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md).
4. A blank **micro-SD card** with **64GB or more** space.
5. An Ethernet cable connected to the Internet (DHCP).
6. A USB keyboard, USB mouse (optional), and an HDMI cable connected to a monitor.

## Create the Ubuntu Installation USB Drive (Windows - UltraISO)

*(On macOS, follow [this `dd` guide](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md) instead.)*

1. Download the [Ubuntu Server 22.04 ISO image](https://releases.ubuntu.com/jammy/ubuntu-22.04.5-live-server-amd64.iso) to your Windows computer.
2. Download and install [UltraISO](https://www.ultraiso.com/download.html). *(The free trial is enough — when it opens, click **Continue to Try**.)*
3. Plug your USB flash drive (**4GB or more**) into your computer. **Warning:** everything currently on this USB drive will be erased.
4. **Right-click** the **UltraISO** icon on your Desktop or Start menu and click **Run as administrator** (click **Yes** if Windows asks for permission). *(This is required so UltraISO can write to the USB drive.)*
5. In the top menu bar of UltraISO, click **File** -&gt; **Open...** (or press **`Ctrl + O`**).
6. Find and select the downloaded Ubuntu Server 22.04 `.iso` file, then click **Open**.
7. In the top menu bar, click **Bootable** -&gt; **Write Disk Image...**.
8. In the **Write Disk Image** window:
   - **Disk Drive:** Double-check that your **USB flash drive** is selected (verify the drive letter and size so you do not erase another drive).
   - **Write Method:** Leave it set to **`USB-HDD+`** (default).
   - Click **Write**.
9. When the warning popup says all data on the USB drive will be lost, click **Yes** to start burning.
10. Wait until the progress bar reaches **100%** and the log box says **"Burn successful!"** (or **"Write completed"**).
11. Click **Close**, exit UltraISO, and safely eject the USB drive from Windows before unplugging it.

### Step-by-Step Setup (Fitlet2)

#### A. Prepare the Hardware

1. Download the [Ubuntu Server 22.04 ISO image](https://releases.ubuntu.com/jammy/ubuntu-22.04.5-live-server-amd64.iso) to your computer and write it to the USB drive.
2. Safely eject the USB drive from your computer and plug it into any USB port on the **fitlet2**.
3. Make sure the fitlet2 is **powered off**. Insert the blank micro-SD card into the fitlet2's SD card slot until it clicks/latches. *(Tip: On a SanDisk micro-SD card, the colored/labeled side faces the bottom of the fitlet2.)*
4. Connect the USB keyboard, HDMI monitor cable, and Internet Ethernet cable to the fitlet2.
   - **Which Ethernet port?** Plug the Internet Ethernet cable into the port **closest to the edge** of the fitlet2 (this port will show up as `enp1s0`). Leave the port next to the power cable (`eno1`) unplugged for now.

#### B. Configure BIOS

5. Press the power button on the fitlet2, then immediately press the **`ESC`** key repeatedly during the fitlet2 splash screen until the **BIOS menu** appears.
6. In the **Main** tab, press **`↓`** to highlight **OS Selection**, press **`Enter`**, select **Linux**, and press **`Enter`**.
7. Press **`→`** to switch to the **Boot** tab.
8. Press **`↓`** to highlight **Setup Prompt Timeout**, press **`Enter`**, type **`1`**, and press **`Enter`**.
9. Press **`↓`** to highlight **Fixed Boot Order Priorities** and press **`Enter`**. Set Boot Options #1 through #6 in this exact order (highlight each one, press **`Enter`**, choose the item, press **`Enter`**):
   - Boot Option #1: **USB HDD**
   - Boot Option #2: **USB CD/DVD**
   - Boot Option #3: **USB Key**
   - Boot Option #4: **SD**
   - Boot Option #5: **HDD**
   - Boot Option #6: **Network**
10. Press **`ESC`** once if needed to return to the top menu bar, then press **`→`** to go to **Save & Exit**. Highlight **Save Changes and Exit** and press **`Enter`** (press **`Enter`** again on **Yes**).

#### C. Install Ubuntu Server 22.04

11. On the black **GRUB** menu, use **`↓`** / **`↑`** to highlight **Try or Install Ubuntu Server** and press **`Enter`**.
12. Wait for the installer to load. On the **Language** screen, highlight **English** and press **`Enter`**.
13. If an **Installer update available** screen appears, leave **Continue without updating** highlighted and press **`Enter`**.
14. On **Keyboard configuration**, leave **English (US)** selected, press **`↓`** to highlight **Done**, and press **`Enter`**.
15. On **Choose type of install**, press **`↑`** to highlight **Ubuntu Server (minimized)**, press **`Space`** so **`(X)`** appears next to it, press **`↓`** to **Done**, and press **`Enter`**.
16. On **Network connections**, check the Internet port and configure them:
    - Verify that `enp1s0` (the Internet port, on the outside) already shows an IP address next to `DHCPv4`.
    - Now configure **`eno1`** (the port right next to the power cable):
    1. Use **`↑`** / **`↓`** to highlight **`eno1`** and press **`Enter`**.
    2. Highlight **Edit IPv4** and press **`Enter`**.
    3. Highlight **IPv4 Method**, press **`Enter`**, select **Manual**, and press **`Enter`**.
    4. Fill in the fields (press **`↓`** to move to the next box):
       - **Subnet:** `10.10.1.0/24`
       - **Address:** `10.10.1.2`
       - **Gateway:** *(leave completely blank)*
       - **Name servers:** `8.8.8.8, 8.8.4.4`
    5. Press **`↓`** to highlight **Save** and press **`Enter`**.
       - Press **`↓`** to highlight **Done** and press **`Enter`**.
17. On **Configure proxy**, leave it blank, highlight **Done**, and press **`Enter`**.
18. On **Configure Ubuntu archive mirror**, leave the default, highlight **Done**, and press **`Enter`**.
19. On **Guided storage configuration** (choosing where to install Ubuntu):
    - Leave **`[X] Use an entire disk`** checked.
    - Check the disk selected below it: make sure it is your **micro-SD card** (its size should match the SD card you inserted, e.g., ~64GB or ~128GB; the name varies by brand).
    - **Important:** Do **NOT** select the built-in internal drive (its name contains **`FLEXXON_M2`**) — that drive is reserved for data storage.
    - Highlight **Done** and press **`Enter`**.
20. On **Storage configuration** (summary screen):
    - Confirm that the new Ubuntu system (**`ubuntu-vg (new)`**) is being created on your **SD card**, while **`FLEXXON_M2`** is listed separately and untouched.
    - If `FLEXXON_M2` is being erased, highlight **Back** and re-select the SD card. Otherwise, highlight **Done** and press **`Enter`**.
21. On **Confirm destructive action** (erasing the blank SD card), press **`↓`** to highlight **Continue** and press **`Enter`**.
22. On **Profile setup**, fill in:
    - **Your name:** `ubuntu`
    - **Your server's name:** *(enter the gateway name given by the project lead)*
    - **Pick a username:** `ubuntu`
    - **Choose a password / Confirm your password:** *(choose a strong password and **write it down / save it in a password manager** — you will need to share it during handoff)*
    - Highlight **Done** and press **`Enter`**.
23. On **Upgrade to Ubuntu Pro**, leave **Skip for now** selected, highlight **Continue**, and press **`Enter`**.
24. On **SSH Setup**, press **`Space`** so **`[X]`** appears next to **Install OpenSSH server**. Press **`↓`** to highlight **Done** and press **`Enter`**.
25. On **Featured Server Snaps**, do not select anything; press **`↓`** to highlight **Done** and press **`Enter`**.
26. Wait for the installation to finish (this may take several minutes). Once you see **Reboot Now** at the bottom, power off the fitlet2 (or select **Reboot Now**, wait for it to shut down/restart, then power off).
27. **Unplug the USB installation drive**, but **leave the micro-SD card inserted**.
28. Press the power button to turn the fitlet2 back on — it will now boot into Ubuntu from the SD card.

### BIOS Update (Fitlet2)

**Optional — when in doubt, do NOT do this!** Instructions are [here](http://www.fit-pc.com/wiki/index.php?title=Fitlet2:_BIOS_Update).

---

## Operating System Installation - Fitlet3

**Target OS:** Ubuntu Server 22.04 (64-bit)

### Fitlet3 SD Card Swap (Reference Only)

- If you ever need to switch between two SD cards on a Fitlet3, the USB SD card reader appears as **`[USB Hard Disk]`** under `BIOS -> Boot -> Fixed Boot Order Priorities`.
- To swap SD cards:
  1. Remove the old SD card and insert the new one.
  2. Enter BIOS (`ESC`), go to **`BOOT -> UEFI USB Hard Disk Drive BBS Priorities -> Boot Option #1`**.
  3. If Boot Option #1 is **Disabled**, press **`Enter`** and change it to **Ubuntu** (the OS name).
  4. Go to **Save & Exit**, select **Save Changes and Exit**, and press **`Enter`**.

### What You Will Need

1. A computer with the [Ubuntu Server 22.04 ISO image](https://releases.ubuntu.com/jammy/ubuntu-22.04.5-live-server-amd64.iso) downloaded.
2. A USB flash drive with **4GB or more** space (all existing data on this USB drive will be erased).
3. Software to write ("burn") the ISO image to the USB drive — e.g., [balenaEtcher](https://etcher.balena.io/), or [`dd` on macOS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md).
4. A blank **micro-SD card** with **64GB or more** space **and a USB SD card reader** (referred to together below as the "SD card").
5. An Ethernet cable connected to the Internet (DHCP).
6. A USB keyboard and an HDMI cable connected to a monitor.

### Step-by-Step Setup (Fitlet3)

#### A. Prepare the Hardware

1. Download the [Ubuntu Server 22.04 ISO image](https://releases.ubuntu.com/jammy/ubuntu-22.04.5-live-server-amd64.iso) to your computer and write it to the USB drive.
2. Safely eject the USB drive from your computer and plug it into a USB port on the **fitlet3**.
3. Make sure the fitlet3 is **powered off**. Insert the micro-SD card into the USB SD card reader and plug the reader into another USB port on the fitlet3.
4. Connect the USB keyboard, HDMI monitor cable, and Internet Ethernet cable to the fitlet3.
   - **Which Ethernet port?** Plug the Internet Ethernet cable into the port **furthest from the edge** of the fitlet3 (this port will show up as `enp1s0`). Leave the port closest to the edge (`eno2`) unplugged for now.

#### B. Configure BIOS

5. Press the power button on the fitlet3, then immediately press the **`ESC`** key repeatedly during the fitlet3 splash screen until the **BIOS menu** appears.
6. Press **`→`** to switch to the **Boot** tab.
7. Press **`↓`** to highlight **Setup Prompt Timeout**, press **`Enter`**, type **`1`**, and press **`Enter`**.
8. Press **`↓`** to highlight **Fixed Boot Order Priorities** and press **`Enter`**. Set Boot Options #1 through #6 in this exact order:
   - Boot Option #1: **USB HDD** (installation USB drive)
   - Boot Option #2: **USB CD/DVD**
   - Boot Option #3: **USB Key**
   - Boot Option #4: **SD**
   - Boot Option #5: **HDD/SSD** (internal drive)
   - Boot Option #6: **Network**
9. Press **`ESC`** if needed, then press **`→`** to go to **Save & Exit**. Highlight **Save Changes and Exit** and press **`Enter`** (press **`Enter`** again on **Yes**).

#### C. Install Ubuntu Server 22.04

10. On the black **GRUB** menu, use **`↓`** / **`↑`** to highlight **Try or Install Ubuntu Server** and press **`Enter`**.
11. Wait for the installer to load. On the **Language** screen, highlight **English** and press **`Enter`**.
12. If an **Installer update available** screen appears, leave **Continue without updating** highlighted and press **`Enter`**.
13. On **Keyboard configuration**, leave **English (US)** selected, press **`↓`** to highlight **Done**, and press **`Enter`**.
14. On **Choose type of install**, press **`↑`** to highlight **Ubuntu Server (minimized)**, press **`Space`** so **`(X)`** appears next to it, press **`↓`** to **Done**, and press **`Enter`**.
15. On **Network connections**, check the Internet port and configure the maintenance port (`eno2`):
    - Verify that **`enp1s0`** (the Internet port) already shows an IP address next to `DHCPv4`.
    - Now configure **`eno2`** (the port closest to the edge of the fitlet3):
    1. Use **`↑`** / **`↓`** to highlight **`eno2`** and press **`Enter`**.
    2. Highlight **Edit IPv4** and press **`Enter`**.
    3. Highlight **IPv4 Method**, press **`Enter`**, select **Manual**, and press **`Enter`**.
    4. Fill in the fields (press **`↓`** to move to the next box):
       - **Subnet:** `10.10.1.0/24`
       - **Address:** `10.10.1.2`
       - **Gateway:** *(leave completely blank)*
       - **Name servers:** `8.8.8.8, 8.8.4.4`
    5. Press **`↓`** to highlight **Save** and press **`Enter`**.
       - Press **`↓`** to highlight **Done** and press **`Enter`**.
16. On **Configure proxy**, leave it blank, highlight **Done**, and press **`Enter`**.
17. On **Configure Ubuntu archive mirror**, leave the default, highlight **Done**, and press **`Enter`**.
18. On **Guided storage configuration** (choosing where to install Ubuntu):
    - Leave **`[X] Use an entire disk`** checked.
    - Select your **micro-SD card (in the USB card reader)** — its name usually contains **`Mass Storage Device`** and its size should match the SD card you inserted (e.g., ~64GB or ~128GB).
    - **Important:** Do **NOT** select the built-in internal drive (its name contains **`NVMe`**), and do **NOT** select the Ubuntu installation USB drive.
    - Highlight **Done** and press **`Enter`**.
19. On **Storage configuration** (summary screen):
    - Confirm that the new Ubuntu system (**`ubuntu-vg (new)`**) is being created on your **SD card**, while the USB installation drive and the built-in drive (**`NVMe`**) remain separate and untouched.
    - If anything looks wrong, highlight **Back** and re-select the SD card. Otherwise, highlight **Done** and press **`Enter`**.
20. On **Confirm destructive action** (erasing the blank SD card), press **`↓`** to highlight **Continue** and press **`Enter`**.
21. On **Profile setup**, fill in:
    - **Your name:** `ubuntu`
    - **Your server's name:** *(enter the gateway name given by the project lead)*
    - **Pick a username:** `ubuntu`
    - **Choose a password / Confirm your password:** *(choose a strong password and **write it down / save it in a password manager** — you will need to share it during handoff)*
    - Highlight **Done** and press **`Enter`**.
22. On **Upgrade to Ubuntu Pro**, leave **Skip for now** selected, highlight **Continue**, and press **`Enter`**.
23. On **SSH Setup**, press **`Space`** so **`[X]`** appears next to **Install OpenSSH server**. Press **`↓`** to highlight **Done** and press **`Enter`**.
24. On **Featured Server Snaps**, do not select anything; press **`↓`** to highlight **Done** and press **`Enter`**.
25. Wait for the installation to finish, then highlight **Reboot Now** and press **`Enter`**.
26. When the fitlet3 restarts and shows the **GRUB** menu, press the power button to **power it off**.
27. **Unplug the USB installation drive**, but **leave the SD card (and its USB reader) plugged in**.
28. Press the power button to turn the fitlet3 back on — it will now boot into Ubuntu from the SD card.

### BIOS Update (Fitlet3)

**Optional — when in doubt, do NOT do this!** Instructions are [here](https://www.fit-pc.com/wiki/index.php?title=Fitlet3:_BIOS_Update).

---

## Local Access via SSH (Recommended for On-Site Setup)

Instead of typing long commands directly on the gateway's monitor, you will connect your laptop to the gateway with an Ethernet cable so you can copy and paste commands from this guide.

### Step 1: Install and Start OpenSSH on the Gateway

On the gateway's keyboard and monitor:

1. When you see `login:`, type `ubuntu` and press **`Enter`**.
2. Type the `ubuntu` password you created and press **`Enter`** *(nothing will appear on screen while typing — this is normal)*.
3. Type the following commands one by one (press **`Enter`** after each line; enter your password if asked for `[sudo] password for ubuntu:`):

```bash
sudo apt update -y
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

- You should see green text saying **`active (running)`**. Press **`q`** to exit the status screen.

4. Verify that `10.10.1.2` is set on `eno1` (Fitlet2) or `eno2` (Fitlet3):

```bash
ip a
```

- Look for `inet 10.10.1.2/24` under `eno1` (Fitlet2) or `eno2` (Fitlet3).
- **Only if `10.10.1.2` is missing** (for example, if you skipped configuring it during Ubuntu installation), run the block below — **for Fitlet3, change `eno1:` to `eno2:`**:

```bash
sudo tee /etc/netplan/99_config.yaml << 'EOF'
network:
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      dhcp4: no
      addresses: [10.10.1.2/24]
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
EOF
sudo chmod 600 /etc/netplan/99_config.yaml
sudo netplan apply
```

### Step 2: Connect Your Laptop to the Gateway

1. Keep the gateway's Internet port (`enp1s0`) plugged into the Internet.
2. Plug an Ethernet cable from your laptop directly into:
   - **Fitlet2:** **`eno1`** (the Ethernet port right next to the power cable)
   - **Fitlet3:** **`eno2`** (the Ethernet port closest to the edge of the device)

### Step 3: Set a Temporary Static IP (`10.10.1.3`) on Your Laptop

- **On Windows 10 / 11:**
  1. Click the **Start** button -&gt; **Settings** (gear icon) -&gt; **Network & internet** -&gt; **Ethernet**.
  2. Next to **IP assignment**, click **Edit**.
  3. Change the dropdown from *Automatic (DHCP)* to **Manual**, then switch **IPv4** to **On**.
  4. Type **IP address:** `10.10.1.3`
  5. Type **Subnet mask:** `255.255.255.0` *(if it asks for Subnet prefix length instead, type `24`)*.
  6. Leave **Gateway** and **DNS** blank, then click **Save**.
- **On macOS:**
  1. Click the **Apple menu ()** at the top-left -&gt; **System Settings** -&gt; **Network**.
  2. Click your **Ethernet** (or **USB LAN**) connection, then click **Details...** -&gt; **TCP/IP**.
  3. Change **Configure IPv4** to **Manually**.
  4. Type **IP address:** `10.10.1.3` and **Subnet mask:** `255.255.255.0`.
  5. Leave **Router** blank, then click **OK**.

### Step 4: Log in to the Gateway via SSH from Your Laptop

1. Open a terminal on your laptop:
   - **Windows:** Press the **`Windows`** key, type `PowerShell`, and press **`Enter`**.
   - **macOS:** Press **`Cmd + Space`**, type `Terminal`, and press **`Enter`**.
2. Type the following command and press **`Enter`**:

```bash
ssh ubuntu@10.10.1.2
```

3. The first time you connect, it will ask: `Are you sure you want to continue connecting (yes/no/[fingerprint])?` — type **`yes`** and press **`Enter`**.
4. Type the gateway's `ubuntu` password and press **`Enter`**. You are now logged into the gateway and can copy-paste all remaining commands!

---

## Install SSH Keys

In your **SSH terminal window** (logged into the gateway), copy and paste the entire block below, then press **`Enter`**:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cat << 'EOF' >> ~/.ssh/authorized_keys
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC0F2x12xyL357P/JiTZzlsa6Kfe4PL07VyW/xf7iocG/1YoZd3QOIpFJ1x4YIMA0YU2VoSi9tecE2mzbudcIm06VbpeXc59fMp5UH0KY8DpSzpk58eLvB78UOsMQ99swiTqYexUHqEfPaEmJfgkwkPvgzuKIcmJkRZuRGb7LurfxTXv5kGSJTJmdhWwSfdAgCJhTzzvGBYFzoC2SkvCsc8O6EGXKRdnoReJ0kSTI8bv2n7cAkMW5LQZPCxEAPsHb2fEbeU3kXqYJV025rWb1Xllp2fyIfy9dzUJP9IOAwdMDFBB+on2HF629DHD879MbkOWmC2/N2tcJ38SRQc8TPNKuiRrfsiuFjNvkghrhSsDYsYLWkP3gpDJkCMjos3To+hamKml3RnfGayPECUSM551kE3ClXwYqUuq9iiaJaMI3UAzKqVRYcO0V4/S20H8hq9vWJjWqw8vJzqzMETrf412a/izvI31LMFNnBa+Il5Z7bxLDsmnMQxsihwuk7i19M= renato@Renatos-MacBook-Pro-2.local
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDP+asvQUgZkgyF5Ov9kOn2RNdYpGNkHvlCVdvyo7SIyal3w6xKrnEDscdvNnnf7pifhTDDEY32/sX05C4hACSD0eT9gHdzzi1rDSFPSGaXqcDL4YYV22h/zwF0AQ/yIKSvegfD2Ko8h3viXLl1ziVvO6ygr5jylwTI2LjzF2adfi4wfm98Hj+W56utyjhCCmzJ79IdDLQLuaspgEFasr/yjLat7g/B24rcm8i1YpIWI4BcU8dDvFAQgCoLpOO+2fg5VOoVoAA6oQbAhl1bXiDgAjJFNhig0t6utYCU0o6MS+HQnZF9Ag3xUnOw+MXXn35oks3Ula9zWH84JquURSS94MG7TptRdHmnBBix0UERridsjbSEZiwj/SZTNxwsIpij1Qyp6O0m4Trc+oVpYqREDGMHG5WsQE+fcX07IH1erlpGOMPf0Oh1MJX9A5ytcmF6G5WddnCN8UKaMqdbu24pO9v51QD1tWTI8P5bQp3zee8QFfZMsYkYU6Ac2H9wuaE= vd@cyrus
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDTf1GNFsGaG5iW2JycihXPL+aqVe3HkxUWlnWiQVtXBR7dijTQbDhx0B7D/QreVK57LEyKJsxP3UQhbS+fIwjS2FNV+rXCRpA6SSm7B9O0x+18chEpJx5G9vGHZOP5W+6HAU2jxpSpfPu3V9tdAfc1wkyZZSUs0t6vnD+BLOPxp6xGz+4FbuV0zB6OQvxk+PusPYwkeWxBQko/uDOg5peLPOmwRGNzGCfJ7Bdxgo9gAeUsUzXh1ntKisI6PcHepgZ5Hg7PQS1FA8IYcyTQbvB5say5mgooyFjCXFtzj6WfFDsonhfG2XZFdVv2JY98241jHdC7CmaHOlI6C07yNBxj ubuntu@rightly-merry-cougar
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDOVrpmTBwRZczE4CMIEx68dzsCCnM3EZ6txU82ldkzD4dx+xQSSqP7wB940sCwrUPAlvgc5z1dCMenh03WArNlxHGZgv0gATDvM8TzTtG8mnvVXDKS7OuC8Tmy83INkQI6WbkE8mhQt4sMXwKgHzgUHEr+t5SeKasRJcrT1N083jS87g2XU0v6Ugo9YVsA4mukwTxMaCkt7kIifdWkoib1ZmHyErfZn0Qr8TMuL2v5fE7ITD1X642+rpGqwQyqy1g3XtzXXUcWPCe4JPb7Ig5H/ZbE3lL4HncoVM9w78kjtJ+oaPRQB2r6MJHIx7SsvAibcPRQsbGl0rvsyM8wEqX1KX5WeM7jWBKuinx5ceV8j02TMz8h+b4x+n+JtCqkaQW/N3W9I2uRMluqMJmaoMorukhmgxcfH10BTsYjD0rvKErd/R9b+idU4baXvo4DGVgfCeVC4cJ1LucZXqiAW0QZmLH5vf8iUqIwlo8jCDr4IfpzHOqI89BPlFPTgcruJBXs03VthXVMcK2DNdg/6eF2ZKKoo7WaW9xpiEa2vsH11eEiZl7SnvU97EJqJJ5pAjitfs1AI5vKiId881jX2PCXmIU+Cpl4TtmNN+AsQQRcxe3WBCga52YYzl/OwOxmc/bJDUwW6C0QZyQTV6uGESNZmg2w959Yt4YyMOID5aW+bw== v.daneshmand@gmail.com
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC4a+bc/k5tu7kx6WAwrLLL2KQaNo4682lXDK3GcWwXKPJ4kqiliPsi8oIIlt1VRozcbgiOUwwgDbn/7QZg3qI3PXVkHHgsE73+8pl7A/5JSPQ4yt+3nZeILi5wBR/v0J7lVhm148XJj8ZbVBbIvC5p+YhfAbV1jVr6Ewv3yvDig9uofDL6CKRxETvHQz9I8HzOxjSNLdSiCxIVWhh+BgbDI9yoanHmHmma9oqHVVjEZaQJZ0dDvIokpH3jSCtu6VfPsPxUPTgZUi63boWQZV1PVUY16raz+KyxXQ+IJJ1SrrlRAjngRLdE0lZa6RYugh3o7eeN9vpDjyfe8roCSAleTr8lZXZRxcwlvwdmlxC7l5K2j7Thrw/E3w0r8sfWA5Jw+fbvL4E1hRoe/g4rNxD1FWzs5kanejKsglqD5bakkM9FO3LRW6l7b193jZR27s1410+r4kW2TogAkc8IDeh2ajjQgfHEjq5tvM3lkgCA94uItKI3RbnxpJy3B1YTSd0= ubuntu@zoe
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDBeYjCALIqW/jOAO2Th0AMsX73yfPNPApn6hkmNE2WrlS0fuanj8s/GbXsriprdEC0to5+GZr/mSEYrmIfXKiAK9a7juw31ODP1VwV0ZQfK74BLdqQ4gelPUzMMNhgtrcWgSJdQwG415MaSxWDbEHF2av4D8L420d3WF1AzrkOcJ+F9Go6/l5wc1k+M2xpwKJcjjmMowNbKz4RvT2H///zAgKwaiLoMgcKIYNpw7hmGfaBo+kwMu6Ezt/adeJgGas2YhqZg5+zEKLVkVEyr2c8UpfhsSxu6we4hwdrDF0NMLeE9DCHh5zwNejxhEuK7dF3fBfOOTwvUc6MwmvlAD5r ubuntu@ip-172-31-11-214
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIpwCP/9QUAaAizkjg8FAtH2xI6p2jYdI8uwwlVUPGFo maelle@zehua
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIF/A0/U05Svf4lsUm7pvw49IpxZqSriq3CT8NXTJBsls Zehua
EOF
chmod 600 ~/.ssh/authorized_keys
```

*(If the remote maintainer also sent you their own SSH public key string, run `echo '<paste_key_here>' >> ~/.ssh/authorized_keys` and press **`Enter`**.)*

---

## Bootstrap Ubuntu and Start Nebula

1. Ask the remote maintainer for the gateway's Nebula certificate archive. It must be a `.zip` or `.tar.gz` file containing `ca.crt`, `host.crt`, and `host.key`.
2. **Upload the certificate archive from your laptop.** Save the `.zip` or `.tar.gz` file in your laptop's **Downloads** folder. If you saved it elsewhere, move it to Downloads first. Leave the archive compressed.

   Keep your gateway SSH window open. Open a **separate window on your laptop** and enter the following commands one line at a time. The first command opens Downloads in the terminal. The second lists the filenames in that folder.

   - **Windows:** Open the **Start** menu, search for **PowerShell**, and open it.

     ```powershell
     cd "$HOME\Downloads"
     Get-ChildItem -Name
     ```

   - **macOS or Linux:** Open **Terminal**. On macOS, press **Cmd + Space**, type `Terminal`, and press **Enter**.

     ```bash
     cd "$HOME/Downloads"
     ls
     ```

   Find the exact name of the archive in the list, including `.zip` or `.tar.gz`. In the same laptop window, type the command below. Replace `Archive.zip` with that exact name and keep the quotation marks. For example, for `Fitlet3 certs.tar.gz`, type `scp "Fitlet3 certs.tar.gz" ubuntu@10.10.1.2:~/`.

   ```bash
   scp "Archive.zip" ubuntu@10.10.1.2:~/
   ```

   Press **Enter**. If asked for a password, enter the gateway's `ubuntu` account password. Wait for the transfer to reach `100%` and for the laptop's command prompt to return. The archive is now in the `ubuntu` home directory on the gateway.

3. Switch back to the **gateway SSH window**. Once the bootstrap script is available on the repository's `main` branch, run the command below. Replace `Archive.zip` with the same filename you used in the upload command.

   ```bash
   (set -o pipefail; curl -fsSL https://raw.githubusercontent.com/FLARE-forecast/miscellaneous/main/gateways/base/bootstraper.sh | sudo bash -s -- "$HOME/Archive.zip")
   ```

   If `curl` is unavailable on the gateway, install it first with `sudo apt-get update && sudo apt-get install -y curl`.

4. Wait for the script to finish. It upgrades Ubuntu packages, installs the gateway tools and `yq`, then installs and starts Nebula. When `needrestart` runs, it lists services that need restarting and leaves the decision to the maintainer. Tell the maintainer if the script reports that Ubuntu needs a reboot, and use the printed Nebula IPv4 address for the handoff checklist.

---

## Handoff Checklist (Complete Before Finishing)

Before unplugging your laptop, confirm all of the following:

- [ ] The gateway stays **powered on** with `enp1s0` plugged into **Ethernet with Internet access**.
- [ ] `ip a show nebula1` shows the gateway's assigned Nebula IP address.
- [ ] Send the following to the remote maintainer:
  - Assigned **Nebula IP address** (from `ip a show nebula1`)
  - Hardware model (**Fitlet2** or **Fitlet3**)
  - The `ubuntu` account **password**
- [ ] Wait for the remote maintainer to confirm they can log in remotely via `ssh ubuntu@<nebula_ip_address>`.
- [ ] *(Cleanup on your laptop)* Unplug your laptop's Ethernet cable from `eno1`/`eno2` and switch your laptop's Ethernet IPv4 setting back to **Automatic (DHCP)** so normal Ethernet works again later.

# Part 2: Remote Configuration (Completed via Nebula)

All remaining steps below are performed remotely over Nebula after on-site handoff.

## Connect to the Gateway via Nebula

```bash
ssh ubuntu@nebula_ip_address
```

## Run the Part 2 configuration script

Run [the Part 2 script](https://github.com/FLARE-forecast/miscellaneous/blob/main/gateways/base/configurer.sh) on the Ubuntu 22.04 amd64 gateway after completing Part 1 and connecting over Nebula. Start with the read-only check.

```bash
curl -fsSL https://raw.githubusercontent.com/FLARE-forecast/miscellaneous/main/gateways/base/configurer.sh -o configurer.sh
sudo bash configurer.sh --check
```

For initial setup, run the command below from an interactive SSH terminal. Replace the example Git name and email with the values for your deployment. The first `sudo` command may ask for the `ubuntu` account password. The current hostname is used unless you supply `--hostname`.

```bash
sudo bash configurer.sh --apply \
  --git-name "Your Name" \
  --git-email "you@example.org" \
  --set-passwords
```

- **Data disk.** The script reuses the existing ext4 filesystem and preserves its contents and Git working trees. If `/data` is neither mounted nor listed in `/etc/fstab`, identify the existing data partition with `lsblk -f` and add `--data-device /dev/sda1` to the command, substituting the actual partition. The script rejects devices on the system disk. Use the manual partitioning steps below only for a blank data disk.
- **Sudo and passwords.** The script installs and validates the passwordless sudo rule for the `ubuntu` account. `--set-passwords` prompts for the `root` account password and then the `ftpuser` password. Use the FTP password configured on the data logger. Omit the option to preserve existing passwords. Confirm an actual FTP upload after connecting the data logger.
- **GitHub.** Use `--prepare-github-key` if the gateway needs a key pair, then register the public key with the intended GitHub account.
- **Network.** The script validates and saves the Netplan configuration. Add `--activate-network` to apply it immediately with timed rollback. When prompted, verify a second Nebula SSH connection before typing `KEEP`. Use `--logger-interface` if the logger port cannot be detected.
- **LoRa and EdgeVPN.** The script installs the LoRa tools. Add `--configure-radio /dev/ttyUSB0` after attaching the RNode, using the actual serial device. Use `--pin-lora-hosts` if the site needs the fixed host mappings. Legacy EdgeVPN is opt-in with `--edgevpn-config FILE`.

Run `bash configurer.sh --help` for the full option list. The manual instructions below cover individual steps and site-specific troubleshooting.

## Enable bash-completion

1. Edit `~/.bashrc`:

```bash
echo 'if [ -f /etc/bash_completion ]; then . /etc/bash_completion; fi' >> ~/.bashrc
```

2. Run the following command:

```bash
source /etc/bash_completion
```

## Configure sudo to run without a password prompt

Run the Part 2 script to configure passwordless sudo for the `ubuntu` account. The script validates the sudoers rule with `visudo` and tests it with cached credentials disabled. From an SSH terminal logged in as `ubuntu`, run the following command to verify the rule again. A successful command returns without prompting.

```bash
sudo -n -k /usr/bin/true
```

This rule applies to commands run with `sudo` from the `ubuntu` account. The `root` account has its own password setting.

## Set password for `root` user

The script prompts for the `root` password when run with `--set-passwords`. To set only this password from an interactive terminal, run the following command.

```bash
sudo passwd root
```

## Change Hostname

Edit the hostname in the following files:

```bash
sudo vi /etc/hostname
sudo vi /etc/hosts
```

Change the hostname without a reboot:

```bash
sudo hostname <new_hostname>
```

Log out and log back in to see the new hostname.

**Note:** Without updating `/etc/hostname` and `/etc/hosts`, this change is not permanent and will be undone after reboot.

## Disable Auto Updates and Unattended Upgrades

Edit the following file:

```bash
sudo vi /etc/apt/apt.conf.d/20auto-upgrades
```

The file should look as follows:

```text
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Unattended-Upgrade "0";
```

## Recover from Kernel Panics and Lockups

Create the following file:

```bash
sudo vi /etc/sysctl.d/panic.conf
```

Add the following lines:

```ini
# Reboot this many seconds after panic
kernel.panic = 20

# Panic if the kernel detects an I/O channel
# check (IOCHK). 0=no | 1=yes
kernel.panic_on_io_nmi = 1

# Panic if a hung task was found. 0=no, 1=yes
kernel.hung_task_panic = 1

# Setup timeout for hung task,
# in seconds (suggested 300)
kernel.hung_task_timeout_secs = 300

# Panic on out of memory.
# 0=no | 1=usually | 2=always
vm.panic_on_oom=2

# Panic when the kernel detects an NMI
# that usually indicates an uncorrectable
# parity or ECC memory error. 0=no | 1=yes
kernel.panic_on_unrecovered_nmi=1

# Panic if the kernel detects a soft-lockup
# error (1). Otherwise it lets the watchdog
# process skip it's update (0)
# kernel.softlockup_panic=0

# Panic on oops too. Use with caution.
# kernel.panic_on_oops=30
```

Load it:

```bash
sudo sysctl -p /etc/sysctl.d/panic.conf
```

[Source](https://www.supertechcrew.com/kernel-panics-and-lockups/)

## Prepare mount point

When replacing a failed OS SD card, inspect the separate data disk before partitioning, formatting, or changing directory ownership. See the [data recovery handoff](#continue-with-flare-deployment-and-initializer).

Check which disk is the SSD using `sudo fdisk -l` (for example, `/dev/sda1`). Create `/data` and mount it.

If you need to partition the disk:

```bash
sudo fdisk /dev/sda
```

Enter `n` to create a new partition, accept defaults, and enter `w` to write.

```bash
sudo mkfs.ext4 /dev/sda1
sudo mkdir /data
sudo vi /etc/fstab
```

Add an entry to `/etc/fstab`:

```text
/dev/sda1 /data ext4 defaults 0 0
```

Mount and change ownership to `ubuntu`:

```bash
sudo mount /data
sudo chown -R ubuntu:ubuntu /data
```

## FTP

For a gateway configured with the Part 2 script, set or restore only the FTP user's password with the command below. Enter the password configured on the data logger.

```bash
sudo passwd ftpuser
```

Add and configure `ftpuser`:

```bash
sudo adduser --home /data/datalogger-data ftpuser
sudo usermod -a -G ftpuser ubuntu
mkdir /data/datalogger-data
mkdir /data/datalogger-raw-data
sudo chmod -R 775 /data/datalogger-data
sudo chmod -R 775 /data/datalogger-raw-data
sudo chown -R ftpuser:ftpuser /data/datalogger-data
sudo chown -R ftpuser:ftpuser /data/datalogger-raw-data
```

Change the configurations:

```bash
sudo vi /etc/vsftpd.conf
```

Uncomment the following line:

```text
write_enable=YES
```

Add the following lines:

```text
# Adjust transferred file permission
chmod_enable=YES
local_umask=002
```

Restart and verify `vsftpd`:

```bash
sudo systemctl restart vsftpd.service
systemctl status vsftpd.service
ftp localhost
sudo tail /var/log/vsftpd.log
```

## Git

Increase the HTTP buffer and timeout limits to 500 MB and 10 minutes respectively:

```bash
git config --global http.postBuffer 524288000
git config --global http.timeout 600
```

Set your Git account's default identity for both `ubuntu` user with and without `sudo`:

```bash
git config --global user.email "v.daneshmand@gmail.com"
git config --global user.name "vahid-dan"
sudo git config --global user.email "v.daneshmand@gmail.com"
sudo git config --global user.name "vahid-dan"
```

Also, [add your SSH public key to your GitHub account](https://github.com/settings/keys).

## Change Timezone to EST

```bash
sudo timedatectl set-timezone EST
```

## `dmesg` without root

To access system logs via `dmesg` without root access:

```bash
echo "kernel.dmesg_restrict = 0" | sudo tee -a /etc/sysctl.conf > /dev/null
sudo sysctl -p
```

## Skip network interface waiting for configuration at startup + Add USB modem network interface configuration

**Note (Remote SSH):** Running `sudo netplan apply` may briefly interrupt your Nebula SSH session; reconnect after a few seconds if disconnected. Also keep `eno1` (Fitlet2) or `eno2` (Fitlet3) statically configured as `10.10.1.2/24` (do not change it back to `dhcp4: true`).

1. Permissions for the network configuration files are too open by default. Change them:

```bash
sudo chmod 600 /etc/netplan/*.yaml
```

1. Edit the network configuration file:

```bash
sudo vi /etc/netplan/00-installer-config.yaml
```

2. Add `optional: true` to interfaces and add the USB modem network interface configuration (preserve your static `eno1`/`eno2` entry from Part 1):

```yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    eno1: # On Fitlet3, use eno2 instead
      dhcp4: no
      addresses: [10.10.1.2/24]
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
      optional: true
    enp1s0:
      dhcp4: true
      optional: true
    enp2s0:
      dhcp4: true
      optional: true
    enx0015ff030033:
      dhcp4: true
      optional: true
    enx0015ff080733:
      dhcp4: true
      optional: true
    enx0015ff025968:
      dhcp4: true
      optional: true
    enx0015ff357651:
      dhcp4: true
      optional: true
  version: 2
```

**Note 1:** The name of one of the network interfaces may be either `enp1s0` or `enp2s0` on Fitlet2/3 devices.

**Note 2:** The exact USB modem network interface name may be different. It should start with `enx`. Run `ip a` to find it from the list of interfaces. Even if you don't have any USB modem connected to the gateway, you still should add the above interfaces to the config file in case you attach a USB modem in the future.

**Note 3:** For issues with pasting in Vi, type `:set paste` when in the Vi editor to keep the original indentation from the copied material.

3. Apply the changes:

```bash
sudo netplan apply
```

## Verify Ethernet interface for data logger connection and field maintenance

This interface (`eno1` on Fitlet2, right next to the power supply cable; `eno2` on Fitlet3, closest to the edge of the device) was configured in Part 1 with static IP `10.10.1.2/24` (laptop maintenance IP: `10.10.1.3/24`, subnet mask `255.255.255.0`; data logger IP: `10.10.1.1/24`).

Verify that the interface is up with `10.10.1.2/24`:

```bash
ip a
```

If it is not configured yet, create `/etc/netplan/99_config.yaml` (replace `eno1` with `eno2` on Fitlet3) and run `sudo netplan apply`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      dhcp4: no
      addresses: [10.10.1.2/24]
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

## Remove tcpdump from AppArmor Profiles

Having `tcpdump` in AppArmor profiles prevents you from using `tcpdump -w` to write the output file in `/data`.

First, check if `tcpdump` is in AppArmor profiles:

```bash
sudo aa-status | grep tcpdump
```

If so, disable it:

```bash
sudo aa-disable tcpdump
```

## Install Docker and EdgeVPN

First, install the latest Docker:

```bash
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
# Make sure you are about to install from the Docker repo instead of the default Ubuntu repo:
apt-cache policy docker-ce
sudo apt install -y docker-ce
sudo systemctl status docker
sudo groupadd -f docker
sudo usermod -a -G docker $USER
```

[Source](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)

Then install EdgeVPN — you'll need a proper `config.json` file for your node, which you can obtain from the password safe storing secrets.

This configures Docker to always restart the container, so there's no need for a crontab entry:

```bash
cd
mkdir .evio
cd .evio
# copy the node's config.json here
echo openvswitch | sudo tee -a /etc/modules > /dev/null
sudo modprobe openvswitch
docker pull edgevpnio/evio-node:latest
docker run -d -v /home/$USER/.evio/config.json:/etc/opt/evio/config.json -v /var/log/evio/:/var/log/evio/ --restart always --privileged --name evio-node --network host edgevpnio/evio-node:latest
```

[Source](https://edgevpn.io/trial/)

## Install LoRa Rnode software

Build and install `tncattach`, which allows using LoRa as an Ethernet NIC:

```bash
sudo apt install -y build-essential
git clone [https://github.com/markqvist/tncattach.git](https://github.com/markqvist/tncattach.git)
cd tncattach
make
sudo make install
```

[Source](https://github.com/markqvist/tncattach)

Install `rnodeconf` to configure the rnode LoRa adapter:

```bash
sudo apt install -y python3-pip
pip3 install rns
```

Pip installs packages in `/home/ubuntu/.local/lib/python3.10/site-packages` by default, but we need to run `rnodeconf` as root. Copy them to the root account's site-packages:

```bash
sudo mkdir -p /root/.local/lib/python3.10/site-packages
cd /home/ubuntu/.local/lib/python3.10/site-packages
sudo cp -r * /root/.local/lib/python3.10/site-packages
sudo chown -R ubuntu.ubuntu /root/.local/lib/python3.10/site-packages
```

With the LoRa rnode device physically connected to a USB port on the gateway, check its configuration:

```bash
cd /home/ubuntu/.local/bin
sudo ./rnodeconf /dev/ttyUSB0 -i
```

If this works, configure the rnode device with the LoRa parameters currently used in the project:

```bash
sudo /home/ubuntu/.local/bin/rnodeconf /dev/ttyUSB0 -T --freq 903000000 --bw 62500 --txp 17 --sf 7 --cr 5
```

[Source](https://github.com/markqvist/rnodeconfigutil)

### Check LoRa Radio USB Connection

To verify if the LoRa radio is connected properly through a USB port:

```bash
lsusb
```

In the output you should see a line similar to:

```text
Bus 001 Device 004: ID 0403:6015 Future Technology Devices International, Ltd Bridge(I2C/SPI/UART/FIFO)
```

## Skip DNS Lookup by DHCP

For LoRa connections, it is essential to lower the internet connection load, e.g., DNS lookup by DHCP.

Edit the following file:

```bash
sudo vi /etc/hosts
```

Add the following lines to skip DNS lookup for these domains:

```text
140.82.114.3 github.com [www.github.com](https://www.github.com)
178.63.26.145 hc-ping.com
185.125.190.56 ntp.ubuntu.com
```

**Note:** The IP addresses may have changed since the last update to this document. Verify that the IP addresses still work.

## Continue with FLARE deployment and initializer

After Part 2, verify the data disk before running `initializer.sh`. An OS SD card failure can require reinstalling Ubuntu while leaving the gateway's separate SSD and its prior data intact.

```bash
lsblk -f
findmnt --mountpoint /data
sudo ls -la /data
```

If `findmnt` shows no mount at `/data`, identify and mount the original data filesystem before assessing its contents. An empty `/data` directory on the OS disk does not tell you whether the separate SSD contains data.

- **Fresh data volume.** Continue with FLARE deployment once you confirm the volume has no prior data or repositories. Part 2 may have created an empty `/data/datalogger-data` directory. The initializer needs that path for a symbolic link. If the path is a real directory and you have confirmed it is empty, run `sudo rmdir -- /data/datalogger-data` before initializing. `rmdir` refuses to remove a nonempty directory. [Deploying FLARE-specific Code on Gateways](https://github.com/FLARE-forecast/flare-forecast.github.io/wiki/Edge-Gateways#run-initializer)
- **Existing data or log repositories.** Back up the data and any unpushed changes. Record the current repository branches, the `/data/datalogger-data` symlink target, and the directory ownership and permissions. Review these before running the initializer. It can recreate the link, pull changes into existing Git working trees, and recursively change ownership and group write permissions. Preserve the existing repositories and configure only the missing components. [Initializer source](https://github.com/FLARE-forecast/miscellaneous/blob/main/gateways/base/initializer.sh)

# Assume you placed the tarball in the current directory

### Short answer – **Yes, those three commands (or their equivalent) are exactly what you have to run to put NetHunter Pro on the POCO F1’s internal eMMC**.

The only things you need to customise are:

|Placeholder|What it really is for the POCO F1|
|---|---|
|`{SOC}`|`sdm845` (the Qualcomm Snapdragon 845 SoC used by the POCO F1)|
|`{DATE}`|The date that appears in the file name you downloaded (e.g. `2025.02`)|
|`{model}`|`beryllium` (the code‑name of the POCO F1) – plus the panel‑variant (`ebbgnt` or `tianmaft`) for the boot image|

Below is a **step‑by‑step, production‑ready procedure** that expands the three‑line recipe, explains why each step is required, and adds the optional safety steps (DTBO erase, slot handling, verification).

---

## 1️⃣ Download the correct QCOM (sdm845) NetHunter Pro release

You have two possible sources:

|Source|Command (Linux)|What you will get|
|---|---|---|
|**Official Kali QCOM build** (large single‑image)|`wget https://kali.org/get/kali-nethunterpro-2025.2-sdm845.img.xz -O nethunter.img.xz`|`kali-nethunterpro-2025.2-sdm845.img.xz` – **already a raw ext4 userdata image** (no `tar`).|
|**Community “QCOM‑20251001” build** (the one you quoted)|`wget https://github.com/Shubhamvis98/kali-pinephone/releases/download/QCOM-20251001/kali_phosh_sdm845_2025.02.tar.xz -O nethunter.tar.xz`|`kali_phosh_sdm845_2025.02.tar.xz` – _contains_ a **sparse** `kali_phosh_sdm845_2025.02.img` and a boot image.|

> **If you are following the GitHub release you posted, you must use the `tar`‑based flow** (the three commands you asked about).  
> If you instead prefer the official archive, you can skip the `tar` step and flash the raw `userdata.img` directly (see the “alternative fastboot flow” at the end).

---

## 2️⃣ Prepare the files on your host PC

bash

```bash
# Assume you placed the tarball in the current directory
cd ~/nethunter          # any working folder you like
mv /path/to/kali_phosh_sdm845_2025.02.tar.xz .
```

### 2.1 Extract the tarball

bash

```bash
# This expands to three files:
#   kali_phosh_sdm845_2025.02.img        (sparse rootfs)
#   boot-beryllium-ebbgnt.img            (boot for the stock EBBG panel)
#   boot-beryllium-tianmaft.img          (boot for the aftermarket Tianma‑FT panel)
tar -xpf kali_phosh_sdm845_2025.02.tar.xz
```

You should now see the three files:

bash

```bash
ls -l kali_phosh_sdm845_2025.02.img boot-beryllium-*.img
# -rw-r--r-- 1 user user  2.2G ... kali_phosh_sdm845_2025.02.img
# -rw-r--r-- 1 user user  95M ... boot-beryllium-ebbgnt.img
# -rw-r--r-- 1 user user  95M ... boot-beryllium-tianmaft.img
```

### 2.2 (Optional) Verify the sparse image size

A sparse image is usually a few hundred MB on disk but expands to several GB when written. You can quickly check that it is indeed a sparse Android image:

bash

```bash
file kali_phosh_sdm845_2025.02.img
# should output something like: “Android sparse image”
```

No further conversion is needed – **fastboot can flash a sparse image directly** (the `fastboot flash userdata …` command will handle it). The `simg2img` step is only required if you intend to write the image with `dd` to an SD‑card, not with fastboot.

---

## 3️⃣ Put the POCO F1 into fastboot mode

1. **Enable Developer Options** → **USB debugging** on the phone (Settings → About Phone → tap _Build number_ 7 times, then back to Settings → Developer options).
2. Connect the phone via a **data‑capable USB‑C cable**.
3. From the PC:

bash

```bash
adb reboot bootloader   # works while Android is running
# or, power off the phone and hold Volume‑Down + Power until the fastboot screen appears
fastboot devices        # you should see something like: 044c12345678  fastboot
```

If `fastboot devices` prints nothing, try the troubleshooting checklist in the previous answer (USB mode, udev rules, etc.).

---

## 4️⃣ Flash the NetHunter image (the three‑line recipe)

### 4.1 Flash the **userdata** (rootfs)

bash

```bash
fastboot flash userdata kali_phosh_sdm845_2025.02.img
# fastboot will display OKAY <hex> for each block written.
```

> **Why `fastboot flash userdata` instead of `dd`?**  
> `fastboot` talks directly to the bootloader and writes to the _partition_ named `userdata`. Using `dd` would require you to know the raw block device (`/dev/mmcblk0pX`) and would only work if the phone were already booted into Android and you had a card‑reader. Fastboot guarantees the image lands in the right place, even on A/B devices.

### 4.2 Flash the **boot** image

Pick the boot image that matches the LCD panel fitted on your POCO F1:

|Panel you have|Boot image to use|
|---|---|
|Stock “EBBG” (the original POCO F1 display)|`boot-beryllium-ebbgnt.img`|
|After‑market “Tianma‑FT” panel (common in “F1 Pro” variants)|`boot-beryllium-tianmaft.img`|

bash

```bash
# Example for the stock panel:
fastboot flash boot boot-beryllium-ebbgnt.img

# If you have the Tianma‑FT panel, replace the file name accordingly.
```

### 4.3 (Optional but strongly recommended) Erase the **dtbo** partition

Some QCOM devices keep a separate **Device Tree Blob Overlay** partition. If it is not cleared, the old DTBO can conflict with the new kernel and you may end up with a boot loop.

bash

```bash
fastboot erase dtbo   # safe to run even if the device does not have a dtbo partition
```

### 4.4 Reboot into NetHunter

bash

```bash
fastboot reboot
```

The phone will now boot the NetHunter kernel, mount the `userdata` partition you just flashed, and start the Kali Linux environment.

---

## 5️⃣ First‑boot verification

1. **Watch the boot screen** – you should see green Linux kernel messages for a few seconds before the login prompt appears.
    
2. **Login** – the default credentials (as listed in the release notes) are:
    
    ```
    username: kali
    password: <your-password>
    ```
    
3. **Update the system** (highly recommended on a fresh install):
    
    bash
    
    ```bash
    sudo apt update
    sudo apt full-upgrade -y
    ```
    
4. **Check Wi‑Fi / Bluetooth** – they work out‑of‑the‑box; if Wi‑Fi is missing, install the firmware:
    
    bash
    
    ```bash
    sudo apt install firmware-qcom-wifi
    ```
    
5. **Test a tool** – e.g., run `nmap` or `aircrack-ng` to confirm the wireless interface is recognized.
    

If everything works, you have a **production‑ready Kali NetHunter Pro phone**.

---

## 6️⃣ Alternative fastboot flow (official Kali image – no `tar` needed)

If you decide to use the **official Kali QCOM image** (`kali-nethunterpro-2025.2-sdm845.img.xz`), the steps are even shorter:

bash

```bash
# 1. Extract the raw userdata image
xz -d kali-nethunterpro-2025.2-sdm845.img.xz   # → kali-nethunterpro-2025.2-sdm845‑userdata.img

# 2. Put phone in fastboot (as above)

# 3. Flash
fastboot flash userdata kali-nethunterpro-2025.2-sdm845‑userdata.img
fastboot flash boot boot-beryllium-ebbgnt.img   # or tianmaft.img
fastboot erase dtbo
fastboot reboot
```

No `tar`, no `simg2img` conversion – the image is already a plain ext4 file.

---

## 7️⃣ Common pitfalls & how to recover

|Problem|Why it happens|Fix|
|---|---|---|
|**Boot loop / black screen** after flashing|Wrong boot image for the panel, or DTBO not erased on a device that needs it.|Re‑flash the correct boot image; run `fastboot erase dtbo` again; then `fastboot reboot`.|
|**fastboot reports “failed to write userdata (error 1)”**|The device is still locked, or the partition size mismatch (e.g., you tried to flash a 16 GB image to a 12 GB partition).|Unlock the bootloader (`fastboot flashing unlock` – will factory‑reset). Ensure you are using the image that matches the POCO F1 (sdm845) and not a PinePhone image.|
|**`fastboot devices` shows nothing after reboot**|USB cable is charge‑only, or wrong driver/udev rule.|Switch to a known good data cable, install Android udev rules (`sudo cp 51-android.rules /etc/udev/rules.d/ && sudo udevadm control --reload-rules`), then retry.|
|**Wi‑Fi not appearing**|Missing firmware packages.|`sudo apt install firmware-qcom-wifi` and reboot.|
|**You need Android back**|You wiped the internal userdata & boot.|If you kept a TWRP backup you can restore it, or you can flash a stock ROM using the regular fastboot flash `system`, `boot`, `vendor` images from the Xiaomi/POCO factory images.|

---

## 8️⃣ TL;DR – one‑liner cheat sheet for the **GitHub tarball** method

bash

```bash
# ----- 1. Get the tarball (once) -----
wget https://github.com/Shubhamvis98/kali-pinephone/releases/download/QCOM-20251001/kali_phosh_sdm845_2025.02.tar.xz -O nethunter.tar.xz

# ----- 2. Extract -----
tar -xpf nethunter.tar.xz        # creates *.img and boot‑*.img files

# ----- 3. Fastboot mode -----
adb reboot bootloader            # or manually boot into fastboot
fastboot devices                # verify phone is seen

# ----- 4. Flash -----
fastboot flash userdata kali_phosh_sdm845_2025.02.img        # rootfs (sparse, OK for fastboot)
fastboot flash boot boot-beryllium-ebbgnt.img               # pick the right boot img
fastboot erase dtbo                                        # optional but safe
fastboot reboot
```

Replace `boot-beryllium-ebbgnt.img` with `boot-beryllium-tianmaft.img` only if your POCO F1 has that aftermarket display.

---

### You are now ready

Run the three commands (or the equivalent short version shown above) **after you have the phone in fastboot mode**. They will fully install Kali NetHunter Pro onto the POCO F1’s internal eMMC, giving you a proper penetration‑testing workstation on a production phone. Good luck, and happy hacking!

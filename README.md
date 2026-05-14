# RYZENADJ-ARCH-PERSISTENT-LIMITS
![Arch Linux](https://img.shields.io/badge/Arch-Linux-blue?logo=arch-linux)
![CachyOS](https://img.shields.io/badge/CachyOS-Optimized-brightgreen)
![AMD](https://img.shields.io/badge/CPU-AMD-ED1C24?logo=amd)
![Ryzen](https://img.shields.io/badge/RyzenAdj-Power%20Limits-orange)

Persistent RyzenAdj power limits for Arch Linux / CachyOS laptops.

This repository provides a hardened systemd service for RyzenAdj that continuously reapplies AMD Ryzen CPU power limits. This is useful on laptops where firmware, ASUS tools, power profiles, or games may reset RyzenAdj values after boot.

# RyzenAdj Persistent Power Limits

## The Problem

On AMD Ryzen laptops, RyzenAdj limits may not stay applied.

Common issues include:

- CPU wattage limits apply at boot but reset later
- Laptop runs cooler at first, then gets hot again
- Gaming overrides power limits
- ASUS firmware resets STAPM / Fast / Slow limits
- `asusd` or ROG Control Center may reapply platform defaults
- Power limits do not survive suspend, resume, or heavy load changes

---

## The Cause

RyzenAdj applies values once.

On some laptops, especially ASUS ROG Ryzen laptops, those values can later be overwritten by:

- Laptop firmware
- BIOS / EC behavior
- ASUS Linux tools
- ROG Control Center
- `asusd`
- power-profiles-daemon
- GameMode
- Suspend / resume
- Launching games

This means a normal one-shot systemd service may not be enough.

---

## The Fix

Use a hardened systemd service that continuously reapplies RyzenAdj limits every few seconds.

This keeps the selected wattage limits active even if the system tries to reset them.

---

# Install RyzenAdj

RyzenAdj may not be available in the normal Arch / CachyOS repositories.

Install it from the AUR:

```bash
yay -S ryzenadj
```

---

# Test RyzenAdj Manually

Run:

```bash
sudo ryzenadj \
  --stapm-limit=25000 \
  --fast-limit=35000 \
  --slow-limit=25000
```

---

# Expected Output

You may see:

```bash
no compatible ryzen_smu kernel module found, fallback to /dev/mem
Sucessfully set stapm_limit to 25000
Sucessfully set fast_limit to 35000
Sucessfully set slow_limit to 25000
```

---

# Important

The `/dev/mem` fallback message is usually okay.

The important part is:

```bash
Sucessfully set
```

If RyzenAdj says the limits were successfully set, it is working.

---

# Default Limits Used

This guide uses a cool and quiet profile:

```bash
STAPM: 25W
Fast Limit: 35W
Slow Limit: 25W
```

---

# What These Limits Mean

```bash
--stapm-limit=25000
```

Controls the platform / skin temperature average limit.

```bash
--fast-limit=35000
```

Controls short CPU boost power.

```bash
--slow-limit=25000
```

Controls sustained CPU power.

---

# Create the Systemd Service

```bash
sudo nano /etc/systemd/system/ryzenadj-persistent.service
```

---

# Paste This

```ini
[Unit]
Description=Persistent RyzenAdj Power Limits
After=multi-user.target

[Service]
Type=simple
ExecStart=/bin/bash -c 'while true; do /usr/bin/ryzenadj --stapm-limit=25000 --fast-limit=35000 --slow-limit=25000; sleep 5; done'
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

---

# Enable the Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ryzenadj-persistent.service
```

---

# Check Service Status

```bash
systemctl status ryzenadj-persistent.service --no-pager
```

---

# Verify RyzenAdj Limits

```bash
sudo ryzenadj --info
```

---

# Monitor While Gaming

Run this while a game is open:

```bash
watch -n1 "sudo ryzenadj --info"
```

---

# Monitor Temperatures

```bash
watch -n1 sensors
```

---

# Result

After applying this fix:

- RyzenAdj limits stay active
- CPU wattage stays controlled
- Lower CPU temperatures
- Less aggressive fan ramping
- Fewer temperature spikes
- Better sustained laptop cooling
- Gaming no longer resets the limits as easily

---

# Why This Works

A normal RyzenAdj command only applies limits once.

This hardened service continuously reapplies the limits:

```bash
RyzenAdj → wait 5 seconds → RyzenAdj again
```

---

# This Ensures

- Firmware resets are corrected
- Game launches do not permanently override limits
- ASUS platform behavior is kept under control
- Power limits stay active during long gaming sessions
- CPU heat is reduced consistently

---

# Recommended Limits

## Cool and Quiet

Best for low temperatures and lower fan noise.

```bash
--stapm-limit=25000 --fast-limit=35000 --slow-limit=25000
```

---

## Balanced Gaming

Best general setup for Ryzen gaming laptops.

```bash
--stapm-limit=35000 --fast-limit=45000 --slow-limit=35000
```

---

## Performance But Controlled

Best for heavier games, compiling, and rendering.

```bash
--stapm-limit=45000 --fast-limit=60000 --slow-limit=45000
```

---

# Editing Your Limits Later

Edit the service:

```bash
sudo nano /etc/systemd/system/ryzenadj-persistent.service
```

---

# Find This Line

```ini
ExecStart=/bin/bash -c 'while true; do /usr/bin/ryzenadj --stapm-limit=25000 --fast-limit=35000 --slow-limit=25000; sleep 5; done'
```

---

# Replace The Values

Example balanced profile:

```ini
ExecStart=/bin/bash -c 'while true; do /usr/bin/ryzenadj --stapm-limit=35000 --fast-limit=45000 --slow-limit=35000; sleep 5; done'
```

---

# Reload and Restart

```bash
sudo systemctl daemon-reload
sudo systemctl restart ryzenadj-persistent.service
```

---

# ASUS ROG Recommended Settings

For ASUS ROG laptops, use this alongside the service:

ROG Control Center profile:

```bash
Balanced
```

EPP:

```bash
Default
```

or:

```bash
balance_power
```

---

# Avoid

Avoid aggressive firmware profiles if your goal is cooling:

```bash
Turbo
Performance
Aggressive EPP
```

These may fight your power limits or increase heat.

---

# Troubleshooting

If the service does not start, check:

```bash
systemctl status ryzenadj-persistent.service --no-pager
```

---

# Check Logs

```bash
journalctl -u ryzenadj-persistent.service --no-pager
```

---

# Check If RyzenAdj Exists

```bash
which ryzenadj
```

Expected:

```bash
/usr/bin/ryzenadj
```

---

# If RyzenAdj Is Missing

Install it:

```bash
yay -S ryzenadj
```

---

# If Limits Still Reset

Restart the service:

```bash
sudo systemctl restart ryzenadj-persistent.service
```

Then monitor:

```bash
watch -n1 "sudo ryzenadj --info"
```

---

# If The Service Spams Logs Too Much

Increase the delay from 5 seconds to 10 seconds.

Edit:

```bash
sudo nano /etc/systemd/system/ryzenadj-persistent.service
```

Change:

```bash
sleep 5
```

to:

```bash
sleep 10
```

Then reload:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ryzenadj-persistent.service
```

---

# Disable The Service

```bash
sudo systemctl disable --now ryzenadj-persistent.service
```

---

# Remove The Service

```bash
sudo rm -f /etc/systemd/system/ryzenadj-persistent.service
sudo systemctl daemon-reload
sudo systemctl reset-failed
```

---

# Optional: Remove RyzenAdj

```bash
yay -Rns ryzenadj
```

---

# Compatibility

- AMD Ryzen laptops
- Ryzen 4000 / 5000 / 6000 / 7000 mobile CPUs
- ASUS ROG laptops
- Zephyrus laptops
- CachyOS
- Arch Linux
- Works with ROG Control Center
- Works with `asusctl`
- Works with KDE Wayland and X11

---

# Tested On

- ASUS ROG Zephyrus Duo 15 SE
- AMD Ryzen 9 5900HX
- CachyOS
- NVIDIA RTX 3080 Laptop GPU

---

# Notes

This does not disable boost completely.

It limits how much power the CPU is allowed to use.

This is usually better than fully disabling turbo boost because the CPU can still boost within a controlled wattage range.

For many Ryzen laptops, this gives better thermals without destroying gaming performance.

Welcome to the fix_wsl2_windows11_build26100plus wiki!

It all started after updating Windows 11 and losing my ubuntu WSL. Everytime I tried to update or install it with "wsl.exe --install" or "--update" I got messages with "catastrophic error" warnings. So I went in a long quest of fixing it with my buddy ChatGPT.

# 🚀 Fixing WSL2 Installation on Windows 11 (Build 26100+)

This guide helps you resolve persistent issues when trying to install WSL2 on **Windows 11 Version 24H2 (Build 26100.3476)** or similar builds, especially when encountering errors like:

- `This update only applies to machines with the Windows Subsystem for Linux`
- `ERROR_MOD_NOT_FOUND`
- `Erro: 50` or `Erro: 14107`
- VirtualMachinePlatform or HypervisorPlatform stuck as "Disabled"

---

## ✅ Working Fix Summary

> "After running `sfc /scannow` and rebooting, I was finally able to enable the required features and install Ubuntu 24.04 LTS successfully."

---

## 🧩 Steps That Solved It

### 1. Check Build Version
```bash
winver
```
Ensure you're on Windows 11 **Build 26100.x or later**.

---

### 2. Enable Required Features (Initial Attempt)
```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism.exe /online /enable-feature /featurename:HypervisorPlatform /all /norestart
```

If you get stuck at 76% or see errors like 14107 or 50 — continue below.

---

### 3. Repair System Files
```powershell
sfc /scannow
```
> After completion, **reboot the system**. This is key.

---

### 4. Confirm Feature Status
```powershell
dism.exe /online /get-features /format:table | findstr /i "Virtual Hyper"
```
They should now say:
```
VirtualMachinePlatform    | Habilitado
HypervisorPlatform        | Habilitado
```

---

### 5. Install Latest WSL Manually
Download the WSL `.msixbundle` manually:
- From the official page or reliable mirror.
- Rename if needed: `Microsoft.WSL_2.4.13.0_x64_ARM64.msixbundle`

Install via PowerShell:
```powershell
Add-AppxPackage "C:\Path\To\Microsoft.WSL_2.4.13.0_x64_ARM64.msixbundle"
```
Check version:
```powershell
wsl --version
```

---

### 6. Install Ubuntu 24.04
```powershell
wsl --install -d Ubuntu-24.04
```

✅ It should now download, register the VM, and install without errors.

---

## 🧠 Troubleshooting Notes

- `ERROR_MOD_NOT_FOUND` usually means `VirtualMachinePlatform` is disabled.
- `Erro: 50` can indicate corrupted system features – use `sfc /scannow`.
- If stuck at 76%, be patient — it can take several minutes.

---

## 📢 Credits & Feedback
This fix is documented thanks to real troubleshooting steps tested by **@JPbio**.

If it helps you, consider giving a ⭐️ on the [[GitHub Repo](https://github.com/JPbio)](https://github.com/JPbio) or sharing the guide!

---

Feel free to fork this guide and update it for your own build/version/platform.
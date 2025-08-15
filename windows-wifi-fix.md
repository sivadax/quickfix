On Windows 10, if no Wi-Fi networks are showing, you can try these quick command-line steps:

1. **Run Network Reset Commands (as Administrator)**

```powershell
netsh winsock reset
netsh int ip reset
ipconfig /release
ipconfig /renew
ipconfig /flushdns
```

2. **Restart WLAN AutoConfig Service**

```powershell
net stop wlansvc
net start wlansvc
```

3. **Check Wireless Adapter Status**

```powershell
netsh interface show interface
```

Look for your Wi-Fi adapter. If it’s *disabled*:

```powershell
netsh interface set interface name="Wi-Fi" admin=enabled
```

4. **Scan for Networks Manually**

```powershell
netsh wlan show networks
```

If networks still don’t show, the adapter driver may be corrupted — reinstall it via **Device Manager**.


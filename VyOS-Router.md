# Configurations

## WAN (Wide Area Network)

Using VirtualBox, enabled the bridge adapter to receive my host's default gateway address and configured it in VyOS.

```text
eth0 = WAN
```

This command assigns eth0 (WAN) to receive an IP address via DHCP 

```text
set interfaces ethernet eth0 address dhcp
```

A description helps identify the purpose; it's always good to document.

```text
set interfaces ethernet eth0 description WAN
```

Always make sure to save changes

```text
commit
save
exit
```

Verify changes

```text
show interfaces
```

<img width="728" height="363" alt="image" src="https://github.com/user-attachments/assets/29a1a0c9-dec0-4c1c-9028-6989e070dfee" />

---

## LAN (Local Area Network)
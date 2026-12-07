---
publish: true
created: 21.06.2024 - 15:46
modified: 23.06.2024 - 12:35
tags:
  - debian
  - linux
  - network
---


# Network Manager

## interfaces

### cli
```bash
nmcli
```

### gnome

```bash
nm-connection-editor
```

### terminal

```bash
nmtui
```

## List connections

```bash
nmcli -f NAME,DEVICE,FILENAME connection show
```

## Bonding interfaces

[Chapter 3. Configuring a network bond | Red Hat Product Documentation](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/configuring-network-bonding_configuring-and-managing-networking#creating-a-network-bond-to-enable-switching-between-an-ethernet-and-wireless-connection-without-interrupting-the-vpn_configuring-network-bonding)

```bash
# create bond onnection
nmcli connection add type bond con-name bond0 ifname bond0 bond.options "mode=active-backup"
# bond wired connection to bond0
sudo nmcli connection modify uuid 2aabf3ba-5ba8-3e0e-bae5-a366da30b829 master bond0
# bond wi-fi connection to bond0
sudo nmcli connection modify Freebox_SORYP24 master bond0
# Set the device associated with the Ethernet connection as primary device of the bond
nmcli con modify bond0 +bond.options "primary=enp2s0f1"
# Configure that NetworkManager automatically activates ports when the bond0 device is activated
nmcli connection modify bond0 connection.autoconnect-slaves 1
#Activate connection
nmcli connection up bond0
```

> [!attention] switch OFF bond connection to use other wifi network
>
>```bash
>nmcli connection down bond0
>```

#### View the bond configuration information

```bash
cat /proc/net/bonding/bond0
```


## Config files samples


> [!note]+ bond0.nmconnection
>
>```embed-bash
>PATH: "vault://Systems/Code_files/bond/bond0.nmconnection" 
>```


> [!note]+ Wired connection 1.nmconnection
>
>```embed-bash
>PATH: "vault://Systems/Code_files/bond/Wired connection 1.nmconnection" 
>```


> [!note]+ Freebox_SORYP24.nmconnection
>
>```embed-bash
>PATH: "vault://Systems/Code_files/bond/Freebox_SORYP24.nmconnection" 
>```



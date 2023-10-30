## Pre Lab:

- Wireguard is an open-source layer 3 VPN that runs over UDP. 

- Minimalist VPN that has been added to the upcoming Linux 5.5 Kernel.  

- Secure and hide both ssh and http session traffic between EC2 and a LAN host. 

- Illustrate how wireguard can be used to secure traffic across an untrusted network. 



## Wireguard

**As ROOT**, Install Wireguard and **create keypairs** on both machines. 

```
sudo apt-get update
  
sudo apt-get install wireguard
```

**Generate A Private and Public Key Pair**

```
wg genkey > privatekey
wg pubkey < privatekey > publickey
wg genkey | tee privatekey | wg pubkey > publickey
```

**Create wg0 interface on both machines:**

```
ip link add dev wg0 type wireguard
```

Set the IP as _10.0.101.1 and 10.0.101.2_, Assign your private key, and set the **Listen Port to 51900**

```
ip address add dev wg0 10.0.101.x/24
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link
```
**Find your Wireguard public key** file on **EACH** machine. **Copy each key to the other machine.**

### Configuring A Peer

**Perform this command on each machine.** 

```wg set wg0 peer <peers-pub-key> allowed-ips <peers-Wireguard-IP>/32 endpoint <peers-endpoint-IP>:51900```

### Inbound Rules

In the **AWS Inbound Rules**, Allow **UDP port 51900**, **ICMP from all addresses**, and **SSH from port 22**

**Save the wireguard configuration**on both machines in the _following directory_:

```wg showconf wg0 | tee /etc/wireguard/wg0.conf```

On Xubuntu LAN add the following line to the end of /etc/wireguard/wg0.conf

```PersistentKeepAlive = 25```

Restart Wireguard and confirm its working as intended: 

```
wg-quick up wg0
wg-quick down wg0
wg show
```

## Testing

SSH to your LAN machine from the AWS machine using the IP assigned in the VPN configuration; It should work. 


Install apache2, create a basic index.html file, and edit the conf file to listen on port 8080 opposed to 80

Start the service

Curl the webpage hosted on the AWS machine using the IP assigned in the VPN configuration on AWS.


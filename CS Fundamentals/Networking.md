# Networking

See also: [HTTP verbs, status codes and REST](../C%23%20.Net/ASP.NET_and_MVC.md#9-web-api--rest).

---

### Q: What is the OSI model, and how does it relate to network protocols?
A seven-layer reference model. Each layer uses the one below it and serves the one above, so problems can be located layer by layer.

| # | Layer | Job | Examples |
|---|---|---|---|
| 7 | Application | Services for applications | HTTP, DNS, SMTP, FTP |
| 6 | Presentation | Format, encryption, compression | TLS (usually placed here), JPEG |
| 5 | Session | Open, manage and close sessions | RPC, NetBIOS |
| 4 | Transport | End-to-end delivery, ports | TCP, UDP |
| 3 | Network | Addressing and routing between networks | IP, ICMP, routers |
| 2 | Data link | Delivery inside one network, MAC addresses | Ethernet, Wi-Fi, switches |
| 1 | Physical | Bits on the medium | Cables, radio, hubs |

- Mnemonic from layer 1 up: "**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way".
- The internet actually uses the simpler **TCP/IP model**: Link, Internet, Transport, Application.

### Q: TCP vs UDP. When would you use each?

| TCP | UDP |
|---|---|
| Connection-oriented (three-way handshake: SYN, SYN-ACK, ACK) | Connectionless |
| Reliable: acknowledgements and retransmission | No delivery guarantee |
| Data arrives in order | May arrive out of order |
| Flow and congestion control | None |
| Slower, larger header (20+ bytes) | Faster, small header (8 bytes) |
| Web, email, file transfer, databases | Video calls, gaming, DNS, live streaming |

- Use **TCP** when every byte matters, and **UDP** when speed matters more than a lost packet.
- HTTP/3 runs over **QUIC**, which adds reliability on top of UDP.

### Q: Explain IP addressing and subnetting.
- An **IP address** identifies a device on a network. IPv4 has 32 bits (`192.168.1.10`); IPv6 has 128 bits.
- It has a **network** part and a **host** part. The **subnet mask**, or CIDR prefix, shows where they split: `/24` = `255.255.255.0` = 24 network bits.
- **Private ranges**: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. **NAT** lets them share a public address.
- **Subnetting** divides a network into smaller ones, for security, less broadcast traffic and better use of addresses.
- Usable hosts = 2^(host bits) − 2, because the network and broadcast addresses are reserved.
```python
import ipaddress

net = ipaddress.ip_network("192.168.1.0/24")
print(net.num_addresses - 2)                          # 254
subnets = list(net.subnets(new_prefix=26))
print([str(s) for s in subnets[:2]])                  # ['192.168.1.0/26', '192.168.1.64/26']
print(len(subnets), subnets[0].num_addresses - 2)     # 4 62
print(ipaddress.ip_address("192.168.1.70") in subnets[1])  # True
```

### Q: What is HTTP, and how do web servers and clients communicate with it?
- **HyperText Transfer Protocol**: a **stateless** request/response protocol at the application layer.
- A **request** has a method (`GET`), a URL, headers and an optional body. A **response** has a status code (`200`), headers and a body.
- Stateless means each request stands alone; cookies, sessions or tokens carry the state.
- **HTTPS** is HTTP over TLS: it encrypts the traffic and verifies the server's identity. Ports: 80 for HTTP, 443 for HTTPS.
- Versions: HTTP/1.1 (persistent connections), HTTP/2 (many requests over one connection), HTTP/3 (over QUIC).

### Q: What happens when you type a URL in the browser?
1. **DNS** turns the domain name into an IP address (checking caches first).
2. The browser opens a **TCP** connection, and a **TLS** handshake follows for HTTPS.
3. It sends an **HTTP request**.
4. The server, often behind a load balancer, returns a **response**.
5. The browser parses the HTML, requests the CSS, JavaScript and images, and renders the page.

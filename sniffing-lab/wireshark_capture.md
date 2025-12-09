# 🧪 Wireshark Traffic Analysis on Public WiFi (Safe & Educational Guide)

This document gives a **comprehensive, defensive-oriented explanation** of what a cybersecurity analyst can observe when capturing network traffic on an unsecured public WiFi network — without providing any harmful instructions.

---

# 📌 1. Purpose of This Document  
This file helps a learner understand:

- What types of traffic appear on WiFi networks  
- What information leaks even when websites use HTTPS  
- How analysts identify abnormal activity  
- How metadata reveals user behavior  
- How defenders interpret captures in Wireshark  

This is *not* a guide for performing any unauthorized capturing.

---

# 📡 2. What Wireshark Actually Sees on Public WiFi  
Wireshark does **not** magically break encryption.

But it *does* reveal an enormous amount of metadata.

### 🔍 On insecure networks, an analyst can observe:

#### **1. DNS Queries**
These reveal:
- Websites the device wants to visit  
- App servers the device contacts  
- Background services pinging home  
- Time-based patterns (every 30s, 60s, etc.)

Example lookups seen:
api.weather.com
ocsp.apple.com
mail.google.com


DNS alone gives a strong fingerprint of user activity.

---

#### **2. DHCP Traffic**
Shows:
- Device manufacturer  
- Device type (iPhone, Samsung, Windows laptop)  
- OS version fingerprints  
- Assigned IP address  
- Renewal intervals  

DHCP packets often contain a **Client Identifier**, a unique value for tracking.

---

#### **3. TLS Client Hello (Metadata Only)**
Even though TLS encrypts the content, the initial handshake includes:

- SNI (Server Name Indication): the website domain  
- Cipher suites supported by the client  
- TLS version  
- Session resumption attempts  

Analysts can see:
Client Hello → "www.netflix.com"


No content is visible — but the destination is.

---

#### **4. Unencrypted HTTP**
If a site doesn’t use HTTPS, content is visible:
- Form submissions  
- URLs  
- Cookies  
- Images  
- API responses  

Public WiFi captive portals often fall into this category.

---

#### **5. Multicast & Broadcast Traffic**
WiFi networks leak:
- ARP requests  
- mDNS service discovery  
- NetBIOS  
- SSDP (for smart devices)  
- Printer discovery traffic  
- Chromecast announcements  

This creates a full list of devices and services on the network.

---

# 🧭 3. How Analysts Use Wireshark to Understand Network Behavior

Wireshark lets defenders analyze traffic patterns such as:

### **1. Device Profiling**
Based on:
- MAC vendor prefix  
- DHCP options  
- mDNS announcements  
- Background traffic signatures  

Example:
> An iPhone will always announce “_apple-mobdev2._tcp.local”.

---

### **2. Detecting Suspicious Behavior**
Analysts look for:
- ARP table conflicts  
- Two devices claiming to be the router  
- Unusual DNS patterns  
- Excessive broadcast traffic  
- Repeated TLS renegotiation attempts  
- Traffic being routed unexpectedly  

These can indicate a man-in-the-middle attempt *or simply misconfiguration*.

---

### **3. Identifying Captive Portals**
Public WiFi often forces a browser login.

Analysts observe:
- HTTP redirect loops  
- Portal IP with a local RFC1918 address  
- Certificates with mismatched domains  

Example:
User tries to visit google.com → redirected to 192.168.0.1/login


This behavior is normal but sometimes abused by attackers.

---

# 📊 4. What A Defender Cannot See  
Even on public WiFi, strong encryption protects most data.

Defenders **cannot** see:
- Passwords on HTTPS websites  
- Encrypted messaging contents  
- Crypto wallet private keys  
- Banking information  
- Email contents  
- Encrypted app traffic (WhatsApp, Instagram, TikTok, etc.)

This section reassures users that encryption still works.

---
# 🛡 5. Defensive Insights for Report Writing  

When you include this in your job portfolio, use a summary like:

> “Performed a full Wireshark analysis focusing on metadata visibility on open WiFi networks, observing DNS, DHCP, ARP, TLS handshakes, multicast traffic, and device fingerprinting. Emphasized privacy exposure risks and defensive monitoring techniques.”

This communicates:
- network analysis skill  
- understanding of encryption  
- defensive thinking  
- awareness of real attacks  

---

# 📌 6. Ethical Reminder  
This document explains what happens **from a defensive analytical perspective only**.  
It does **not** include harmful steps for capturing or intercepting traffic.


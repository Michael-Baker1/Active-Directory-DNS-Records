# Active Directory DNS Records (A, CNAME, and Cache Exercises)

![Azure](https://img.shields.io/badge/Azure-Cloud-blue?logo=microsoftazure)
![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D6?logo=windows)
![Windows 10](https://img.shields.io/badge/Windows_10-OS-blue?logo=windows10)
![DNS](https://img.shields.io/badge/DNS-Networking-orange?logo=cloudflare)
![Active Directory](https://img.shields.io/badge/Active_Directory-Domain_Services-2E77BC?logo=microsoft)

---

## 🎯 Objective  
The goal of this lab was to get hands-on with **DNS records inside Active Directory**, including A-records, CNAME records, and DNS cache. I wanted to see how records are created, how clients resolve them, and what happens when you change them.

---

## 🖥️ Environment Setup
- **Platform:** Microsoft Azure  
- **VMs:**
  - DC-1 → Windows Server 2022, configured as a Domain Controller  
  - Client-1 → Windows 10, joined to the domain `mydomain.com`  
- **Accounts:** `mydomain.com\jane_admin` (Domain Admin)  

---

## 🔧 What I Did

### 1. A-Record Exercise
- Logged into **DC-1** as `jane_admin` and **Client-1** as admin.  
- From Client-1:  
  - Tried to `ping mainframe` → failed.  
  - Ran `nslookup mainframe` → failed (no DNS record).  
- On DC-1:  
  - Created a new **A-record** for `mainframe`, pointing to DC-1’s private IP.  
- Back on Client-1:  
  - Pinging `mainframe` now worked ✅.  

---

### 2. Local DNS Cache Exercise
- On DC-1:  
  - Updated `mainframe` A-record to point to `8.8.8.8` (Google DNS).  
- On Client-1:  
  - Pinging `mainframe` still resolved to the old IP (cached).  
  - Verified cache with `ipconfig /displaydns`.  
  - Flushed cache with `ipconfig /flushdns`.  
  - Verified cache cleared → then `ping mainframe` showed the new record ✅.  

---

### 3. CNAME Record Exercise
- On DC-1:  
  - Created a **CNAME record**: `search` → `www.google.com`.  
- On Client-1:  
  - Pinging `search` resolved to Google.  
  - Verified with `nslookup search` → showed results of the CNAME record.  

---

## 📚 What I Learned
- **DNS A-records** map hostnames directly to IP addresses.  
- **DNS cache** means clients may not immediately pick up record changes unless flushed.  
- **CNAME records** act as aliases (one hostname points to another).  
- Real-world networks rely heavily on DNS hygiene — outdated or broken records can break services fast.  

---

## 🌍 Why This Matters
Understanding **DNS inside Active Directory** is foundational for IT, networking, and cybersecurity roles.  
- Admins constantly work with DNS when troubleshooting name resolution issues.  
- Cached records can explain why some users see “old” results while others resolve correctly.  
- CNAMEs are widely used in enterprise environments for scalability and easier management.  

---

## 📸 Screenshots  
- DNS Manager showing the new **A-record**.  

<img width="1687" height="922" alt="2" src="https://github.com/user-attachments/assets/416e5ad3-9a84-4e97-9565-c6ffde9f17c0" />

- After `ipconfig /flushdns`, empty cache, `ipconfig /displaydns` showing cached record, Successful `ping mainframe` after A-record added.  

<img width="1097" height="907" alt="3" src="https://github.com/user-attachments/assets/3d6e3748-10ab-4585-bd4c-9e8414a61a21" />

- DNS Manager with **CNAME record** created.

  <img width="961" height="599" alt="4" src="https://github.com/user-attachments/assets/eed73976-c602-476b-9d5a-4a6bcc820282" />
 
- `nslookup search` resolving to Google.

 <img width="1224" height="881" alt="5" src="https://github.com/user-attachments/assets/5e8c79a9-4525-47fe-9e35-a5016640e77a" />

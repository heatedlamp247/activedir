# 💻 Active Directory Project
Based off this [video](https://www.youtube.com/watch?v=MHsI8hJmggI&t=3s)

---
# 📖 Project Summary 
- Created a domain controller (DC) and client using VirtualBox ✔️

- Created a custom domain with several non-admin level users along with one admin user ✔️

- Added tools such as DHCP, Active Directory Domain Services, DNS, Remote Access, and many more ✔️

- Set up a virtual domain network based off of the video ✔️

- Enabled/Set up an "external adapter" that receives internet connection along with "internal adapters" that provide internet to clients ✔️

- Modified a script that created 1,000 non-admin user accounts within my domain ✔️

- Set up Windows Server 2019 and Windows 10 Professional virtual machines ✔️
---

# 🗄️ Virtual network overview 

<img width="965" height="567" alt="image" src="https://github.com/user-attachments/assets/071bb0f5-c61b-4eb3-aef9-d64ed24d5517" />

[Image Credit](https://www.youtube.com/watch?v=MHsI8hJmggI&t=3s)

---

# 💥 Resolved Issues 

- Ran into an issue where the domain and default gateway weren't recognized when using the command ipconfig
  - This further created issues where the domain controller was receiving internet, the client was connected to the network but wasn't receiving any internet
- Resolved an issue where the Virtual Machine screen was frozen or black, giving the illusion it was frozen
  - This is due to a CPU core scaling issue with VirtualBox where adding more CPU cores does the opposite of making the virtual machine faster

---

# 📊 Future Ambitions/side comments 

- I plan to add more features in line with being in an IT department (This is my first time doing this so bear with my unfamiliarity of Active Directory)
- Managing what applications are on each client, as well as adding specific applications to each client
- Limiting settings/privileges

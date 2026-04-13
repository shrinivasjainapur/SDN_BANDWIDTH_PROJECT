# SDN Mininet Project – Bandwidth Measurement and Analysis

## 📌 Problem Statement
To measure and compare bandwidth across different network topologies using Software Defined Networking (SDN) with Mininet and POX controller.

---

## 🎯 Objectives
- Implement SDN using Mininet and POX controller  
- Demonstrate controller–switch interaction  
- Measure bandwidth using iperf  
- Compare performance across multiple topologies  

---

## 🛠️ Tools Used
- Mininet  
- POX Controller  
- Open vSwitch  
- iperf  
- Ubuntu (VMware/VirtualBox)  

---

# ⚙️ COMPLETE SETUP (ALL COMMANDS)

## 🔹 1. Update System
```bash
sudo apt update
sudo apt upgrade -y
🔹 2. Install Required Packages
sudo apt install mininet -y
sudo apt install openvswitch-switch -y
sudo apt install iperf -y
sudo apt install python3.10 -y
🔹 3. Clone POX Controller
cd ~
git clone https://github.com/noxrepo/pox.git
🔹 4. Clean Previous Mininet Runs (IMPORTANT)
sudo mn -c
🚀 RUNNING THE PROJECT
🔹 Step 1: Start POX Controller
cd ~/pox
python3.10 pox.py bandwidth_pox openflow.of_01 --port=6633

👉 Keep this terminal OPEN

🌐 TOPOLOGY 1: SINGLE
🔹 Step 2: Run Mininet
sudo mn --topo single,3 --controller=remote,ip=127.0.0.1,port=6633
🔹 Step 3: Test Connectivity
pingall
🔹 Step 4: Bandwidth Test
h1 iperf -s &
h2 iperf -c h1
🔹 Step 5: Exit Mininet
exit
sudo mn -c
🌐 TOPOLOGY 2: LINEAR
🔹 Run Mininet
sudo mn --topo linear,3 --controller=remote,ip=127.0.0.1,port=6633
🔹 Test
pingall
h1 iperf -s &
h2 iperf -c h1
🔹 Exit
exit
sudo mn -c
🌐 TOPOLOGY 3: TREE
🔹 Run Mininet
sudo mn --topo tree,depth=2,fanout=2 --controller=remote,ip=127.0.0.1,port=6633
🔹 Test
pingall
h1 iperf -s &
h2 iperf -c h1
🔹 Exit
exit
sudo mn -c
🔥 OPTIONAL (Bandwidth Limiting)
🔹 Run with limited bandwidth
sudo mn --topo single,3 --link tc,bw=10 --controller=remote,ip=127.0.0.1,port=6633
🔹 Test
h1 iperf -s &
h2 iperf -c h1

# NetPractice

A networking fundamentals project focused on understanding TCP/IP addressing and configuring small-scale networks through practical exercises.

## 📋 Table of Contents

- [About](#about)
- [Project Overview](#project-overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [How to Use](#how-to-use)
- [Level Solutions](#level-solutions)
- [Key Concepts](#key-concepts)
- [Evaluation](#evaluation)
- [Tips and Resources](#tips-and-resources)

## 🎯 About

NetPractice is a hands-on training exercise designed to introduce students to networking basics. Through 10 progressive levels, you'll learn how to:

- Configure network interfaces
- Set up proper IP addressing
- Configure subnet masks
- Establish routing tables
- Troubleshoot network connectivity issues

## 📚 Project Overview

**Version:** 4.0  
**Levels:** 10 (Level 1 - Level 10)  
**Format:** Web-based training interface  
**Submission:** 10 JSON configuration files (one per level)

### Network Simulation

The project uses a simulated network environment accessible through a web browser. Each level presents a non-functional network diagram that you must configure correctly to achieve the specified goal.

## 🔧 Prerequisites

To complete this project successfully, you should understand:

- **IP Addressing**: IPv4 address structure and format
- **Subnet Masks**: How to calculate and apply subnet masks
- **CIDR Notation**: Understanding /24, /26, /28 notation
- **Routing**: Basic routing concepts and default gateways
- **Network Classes**: Class A, B, and C networks
- **Subnetting**: How to divide networks into smaller subnets

### Recommended Knowledge

- Binary to decimal conversion
- Network vs. host portions of IP addresses
- Broadcast addresses
- Network address ranges

## 🚀 Installation

1. **Download the project files**
   - Download the file attached to the project page
   - Extract files to your preferred directory

2. **Launch the interface**
   - Open `index.html` in your web browser
   - Enter your login to practice mode
   - Leave empty for correction mode

3. **Clone the repository (for submission)**
   ```bash
   git clone [your-repo-url]
   cd NetPractice
   ```

## 💻 How to Use

### Interface Navigation

1. **Start a Level**: Click on any of the 10 available levels
2. **Read the Goal**: Check the objective at the top of the window
3. **Configure the Network**: Fill in the unshaded fields with appropriate values
4. **Verify Configuration**: Click `[Check again]` to test your setup
5. **Export Config**: Use `[Get my config]` to download your solution
6. **Proceed**: Once successful, move to the next level

### Controls

- **[Check again]**: Validates your current configuration
- **[Get my config]**: Downloads your configuration as a JSON file
- **Logs**: Check the bottom of the page for error messages and hints

## 📁 Level Solutions

This repository contains solutions for all 10 levels:

```
NetPractice/
├── level1.json    # Basic interface configuration
├── level2.json    # Introduction to subnet masks
├── level3.json    # Multiple hosts on a network
├── level4.json    # Router configuration basics
├── level5.json    # Default routing
├── level6.json    # Internet connectivity
├── level7.json    # Multiple routers and networks
├── level8.json    # Complex routing scenarios
├── level9.json    # Advanced multi-network setup
└── level10.json   # Complete network with all concepts
```

### Level Progression

Each level builds upon previous concepts:

| Level | Focus Area |
|-------|-----------|
| 1-2 | Basic IP addressing and subnet masks |
| 3-4 | Switch configuration and router introduction |
| 5-6 | Default routes and internet connectivity |
| 7-8 | Multiple routers and route tables |
| 9-10 | Complex networks with multiple subnets |

## 🧠 Key Concepts

### IP Address Components

```
IP Address: 192.168.1.100
Subnet Mask: 255.255.255.0 (/24)
Network Address: 192.168.1.0
Broadcast Address: 192.168.1.255
Usable Hosts: 192.168.1.1 - 192.168.1.254
```

### Common Subnet Masks

| CIDR | Subnet Mask | Hosts |
|------|-------------|-------|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

### Routing Concepts

- **Default Route**: `0.0.0.0/0` - catches all traffic not matching other routes
- **Gateway**: The router IP address used to reach other networks
- **Route Table**: List of network destinations and their corresponding gateways

### Private IP Ranges

- **Class A**: 10.0.0.0 - 10.255.255.255 (10.0.0.0/8)
- **Class B**: 172.16.0.0 - 172.31.255.255 (172.16.0.0/12)
- **Class C**: 192.168.0.0 - 192.168.255.255 (192.168.0.0/16)

## 📝 Evaluation

### Defense Requirements

During evaluation, you will:

1. **Complete 3 random levels** from the training platform
2. **Time limit**: 15 minutes total
3. **No external tools** allowed (calculator like `bc` is permitted)
4. **Explain your reasoning** for configuration choices

### Evaluation Criteria

✅ Correct IP addressing within valid ranges  
✅ Proper subnet mask configuration  
✅ Valid routing table entries  
✅ Network connectivity achieved  
✅ Understanding of networking concepts  

### Possible Modifications

You may be asked to:
- Modify an IP address or subnet mask
- Add a new route to a routing table
- Explain why a certain configuration works
- Troubleshoot a broken configuration

## 💡 Tips and Resources

### Problem-Solving Strategy

1. **Identify the network segments** - Count how many separate networks exist
2. **Check IP ranges** - Ensure IPs are in the same subnet where needed
3. **Verify subnet masks** - All devices in a network need compatible masks
4. **Configure routes** - Set up proper gateways for inter-network communication
5. **Use the logs** - Error messages provide valuable debugging information

### Common Mistakes to Avoid

❌ Using IP addresses outside the allowed subnet range  
❌ Mismatched subnet masks on the same network  
❌ Incorrect gateway addresses in routing tables  
❌ Forgetting to configure default routes  
❌ Using network or broadcast addresses for hosts  

### Useful Tools

- **Subnet Calculator**: For quick subnet calculations
- **Binary Converter**: To understand IP/mask relationships
- **bc Calculator**: Simple math during evaluation (allowed)

### Learning Resources

- **TCP/IP fundamentals** - Understanding the protocol stack
- **Subnetting tutorials** - Practice subnet calculations
- **CIDR notation guides** - Learn shorthand notation
- **Routing basics** - How routers forward packets

## 📤 Submission

1. **Place all 10 JSON files** at the root of your repository:
   ```
   level1.json
   level2.json
   level3.json
   ...
   level10.json
   ```

2. **Commit and push**:
   ```bash
   git add level*.json
   git commit -m "Add NetPractice level solutions"
   git push origin main
   ```

3. **Verify** all files are correctly named and in the root directory

## 🎓 Skills Developed

Through this project, you will develop:

- **Technical Skills**:
  - TCP/IP addressing
  - Subnet calculation
  - Routing configuration
  - Network troubleshooting

- **Problem-Solving**:
  - Logical thinking
  - Systematic debugging
  - Pattern recognition

- **Practical Knowledge**:
  - Real-world network scenarios
  - Configuration best practices
  - Network design principles

---

**Good luck with your NetPractice journey! 🚀**

*Remember: Understanding networking fundamentals is crucial for any IT professional. Take time to truly grasp these concepts, not just complete the levels.*

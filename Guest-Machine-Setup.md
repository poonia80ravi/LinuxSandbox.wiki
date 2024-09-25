### Guest Machine Setup

1. **Install Linux Distribution**: For testing, install a Linux distribution, such as Ubuntu 20.04.
2. **Install Sysdig**: Sysdig is essential for collecting system call data from processes.
3. **Enable Root Access**: Set the root password and enable graphical root login. This is generally not recommended due to security risks, but it’s necessary for running executables with full permissions and monitoring tools.
    - Switch to the root user:
        
        ```bash
        sudo su
        
        ```
        
    - Set the root password:
        
        ```bash
        passwd
        
        ```
        
    - Configure the display manager (e.g., gdm) to allow graphical root login:
        
        ```bash
        sudo nano /etc/gdm3/custom.conf
        
        ```
        
    - Uncomment the line `#WaylandEnable=false`, save the file, and restart the guest machine.
4. **Networking Setup**: Configure the virtual machine’s network to ensure communication between the host and guest machines. It’s recommended to use static IP addresses for the VM. You can verify the network configuration by pinging the guest machine from the host.
    - For a GUI-based setup:
    Go to `Settings -> Network -> Connected network settings` in VirtualBox and configure accordingly.

https://lh7-rt.googleusercontent.com/docsz/AD_4nXcapbB8cm-pe8nksEBWA3yRrmQi4weNqrx_fqob66rh05FsCSUGjVco4GmNg4EXmqIu3kUmiEaMduSH3pcT8cwjdQSZ85AHC1Pv1aOiE9IP3ApCwLRAT6JxKvv8adIw2-f5w1e-526lp6dsBor6GwUJX_sP?key=J1wS_07rIKvlGEGrcNKoDA

After configuring the virtual machine network, follow these steps to finalize the setup:

1. **Select IPv4 Method**: Set the IPv4 method to **Manual**.
2. **Turn Off DNS**: Disable DNS to prevent automatic DNS configuration.
3. **Enter Network Details**:
    - **Address**: Input the static IP address you want to assign to the guest machine.
    - **Gateway**: Set this to the host machine’s `vboxnet0` IP address.
    - **DNS**: Also, use the host machine’s `vboxnet0` IP address.

This configuration ensures that the VM uses a static IP, with proper routing through the host machine.

https://lh7-rt.googleusercontent.com/docsz/AD_4nXdJVnCrWpDQsIsLZ67onVPw20N_BNNbCtMVF5PxPel_nZb-V7nus4JuHinY0kiktTqIRNWn46bPIi6eC2iFTv2CQtU7U0-3YK6gC_P8yHd8rsa2fRCc06opIjFzTpDlEniiQxu32904DX2LxVcyZzuPSPfX?key=J1wS_07rIKvlGEGrcNKoDA

### Assigning a Static IP Address Using Netplan

1. **Locate the Netplan Configuration File**:
    - Netplan configuration files are typically stored in the `/etc/netplan/` directory and have a `.yaml` extension.
    - To find the correct file, list the contents of the `/etc/netplan/` directory:
        
        ```bash
        ls /etc/netplan/
        
        ```
        
    - Open the appropriate `.yaml` file in a text editor (e.g., `nano`, `vim`):
        
        ```bash
        sudo nano /etc/netplan/<your-configuration-file>.yaml
        
        ```
        
2. **Modify the Configuration**:
    - Add or modify the following lines to configure the static IP address:
        
        ```yaml
        network:
          version: 2
          renderer: networkd
          ethernets:
            <your-network-interface>:
              dhcp4: no
              addresses:
                - <static-ip-address>/24
              gateway4: <gateway-ip-address>
              nameservers:
                addresses:
                  - <dns-ip-address>
        
        ```
        
    - Replace `<your-network-interface>` with the name of your network interface (e.g., `eth0`).
    - Replace `<static-ip-address>` with the desired static IP address (e.g., `192.168.56.101`).
    - Replace `<gateway-ip-address>` with the host machine’s `vboxnet0` IP address (e.g., `192.168.56.1`).
    - Replace `<dns-ip-address>` with the same IP as the gateway if you’re using the host machine for DNS, or specify another DNS server.
3. **Apply the Configuration**:
    - Save the file and apply the new network configuration:
        
        ```bash
        sudo netplan apply
        
        ```
        
4. **Verify the Configuration**:
    - Check that the network interface is using the static IP address you configured:
        
        ```bash
        ip a
        
        ```
        
    - You should see the static IP address assigned to your network interface.

https://lh7-rt.googleusercontent.com/docsz/AD_4nXfJTBmoIDc0ExfkXKKEKW4unHicu6SNYJUsJKM3RygogHqcLUg2zQMH-lH65H_OxKY79TgcuRmiHJ2Zu3Cgi20OmQ4ckYGgka0Cv3YKvxQvBLMxsmM6G86RJ22x1Po997TSzS9vM_BL237rckJ94L41chpf?key=J1wS_07rIKvlGEGrcNKoDA

**Memory Forensics Setup with Volatility**

For memory forensics, we use the open-source tool **Volatility**. To properly configure Volatility 2 on a Linux system, follow these steps:

1. **Build a Custom Linux Image Profile**:
    - **Install Debug Symbol Packages**: Debug symbol packages are necessary for creating a custom profile. Follow the instructions provided in the blog below to install these packages:
        - [[Ubuntu Debug Symbol Packages](https://wiki.ubuntu.com/Debug%20Symbol%20Packages)](https://wiki.ubuntu.com/Debug%20Symbol%20Packages)
2. **Install Volatility 2**:
    - Install Volatility 2 on the guest machine by following the instructions provided on the official GitHub repository:
        - [[Volatility 2 Installation](https://github.com/volatilityfoundation/volatility)](https://github.com/volatilityfoundation/volatility)
3. **Install Dwarfdump Tool**:
    - Dwarfdump is required to extract debugging information from binary files. Install it using the following command:
        
        ```bash
        sudo apt-get install -y dwarfdump
        
        ```
        
4. **Create the Module Dwarf File**:
    - Navigate to the Volatility Linux tools directory and run `make` to generate the dwarf file:
        
        ```bash
        cd volatility/tools/Linux/
        make
        
        ```
        
5. **Create and Store the Zip File**:
    - After generating the dwarf file, create a zip file for the module and store it in the specified path:
        
        ```bash
        cd volatility/tools/Linux/
        zip -r module.zip ./
        mv module.zip ../../volatility/plugins/overlays/Linux/
        
        ```
        
    - This zip file will contain the necessary information for Volatility to analyze memory dumps on the specific Linux distribution you're using.

https://lh7-rt.googleusercontent.com/docsz/AD_4nXf1XXxKAmrYt9d4Idk9fDLkEH6hzdAgOP-c_vrvq8BaSVf3GIJ3Skh1Npl8qp-BGJVQRxevYS6H3dc5NGgdVJPtN69Ce0rAHYYOYVJ1t4rko9ICUW9gHpauHJnHvVgAdfAJ02E2N2PFKm5eP-3CRqe0XrY?key=J1wS_07rIKvlGEGrcNKoDA

### Configuring Volatility 3 for Memory Forensics

To effectively use Volatility 3 for memory forensics, follow these steps:

1. **Install Debug Symbol Packages**:
    - Debug symbol packages are essential for creating custom profiles for memory analysis. Install them by following the instructions in the blog below:
        - [[Ubuntu Debug Symbol Packages](https://wiki.ubuntu.com/Debug%20Symbol%20Packages)](https://wiki.ubuntu.com/Debug%20Symbol%20Packages)
2. **Install the Dwarf2json Tool**:
    - The `dwarf2json` tool is used to convert DWARF debugging information into JSON format, which is necessary for Volatility 3 to interpret the memory structures of your Linux kernel. Install `dwarf2json` by following the steps below:

https://lh7-rt.googleusercontent.com/docsz/AD_4nXe1K3TBoYuwiBtTKW2GJldMd1BOisEhp98JU2PUeZCsDf-rxOnrHgctoh_cT5yzCu8CMnUUOqa0oA836fPnBGYg5bZWmwgETi7SjlasbXFBy1v6JgCnwQBC3D1HfxxT88JxD4DsJBzuHQPt2f6V1RG1PrY?key=J1wS_07rIKvlGEGrcNKoDA

3. Use the below command to create the Linux profile.

https://lh7-rt.googleusercontent.com/docsz/AD_4nXdgFwaheWb6LsRs9wSG1RcNUSVaB3LmlfNCQQPXDWmLscTq2cpAFDTHdqZoVSKbH7rxiWUHjjrYnQgH-ZrwE8upz8Vvu8xMlEiMo4ncdKdVR2Stsd4O-nSaDY8qgwsROc7cP8wOr2sk-ogBz0yBxVZBZxwi?key=J1wS_07rIKvlGEGrcNKoDA

4. Store the JSON file in the path given below.
    
    ```bash
    **volatility3/volatility3/symbols/**
    ```
    

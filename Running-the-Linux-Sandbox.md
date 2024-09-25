### Running the Linux Sandbox

To successfully run the Linux sandbox, follow these steps:

### 1. **Update the Configuration File (`conf.py`)**

1. **Guest Virtual Machine**:
    - **IP Address and Interface**: Update the IP address and the network interface name of the guest virtual machine.
    - **Virtual Machine Name**: Specify the name of the virtual machine.
    - **Virtual Machine Snapshot**: Set the snapshot name that will be used for analysis.
    - **Virtual Machine Credentials**: Provide the credentials (username and password) for accessing the virtual machine.
2. **Memory Forensics**:
    - **Volatility Path**: Update the path to the Volatility (`vol.py`) script.
    - **Symbol Directory**: If using Volatility 3, update the path to the symbol directory.
    - **Memory Dump**: Assign the value `'yes'` to the `dump_memory` variable if you wish to dump the VM's memory during analysis.
3. **Capa Tool**:
    - **Capa Signature and Rules Path**: Update the paths to the Capa signature and Capa rules files in the `conf.py` file.
    - **Timeout Variable**: Set the `timeout` variable to specify how many seconds the malware should run for dynamic analysis.

### 2. **Run the Python Script (`run.py`)**

After updating the configuration file, you can run the sandbox using the following command. Replace `<malicious file>` with the name of the file you want to analyze and `<vm name>` with the name of the virtual machine:

```bash
python3 linux_sandbox.py submit --filename <malicious file> --machine <vm name> --timeout 30

```

To view available options and understand how to use the sandbox, you can run the help command.

### 3. **Analysis Output Directory**

The results of the analysis will be stored in the following directory:

```bash
/home/<username>/linuxbox/

```

Replace `<username>` with your actual username.
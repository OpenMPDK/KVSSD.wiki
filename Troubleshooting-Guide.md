# KVSSD Troubleshooting Guide

* **"kv_initialize_device failed 0xffffffee" error. **

User must run program with root privileges. Therefore users run the program as root or use sudo

* **"kv_initialize_device failed 0x20 - KVS_ERR_UNCORRECTIBLE" error**

KV Kernel driver is not installed and users must run re_insmod.sh in 

KVSSD/PDK/driver/PCIe/kernel_driver/kernel_{kernel_version}/re_insmod.sh
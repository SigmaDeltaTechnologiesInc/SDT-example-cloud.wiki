# SDT-example-cloud

## 1. Getting started

Connecting to PELION example for Mbed OS

### 1-1. Supported board

- SDT64B with SDT3976C(Wi-Fi component) and SDT6378C(SD-card component)

### 1-2. Import the example code

From the command-line, import the example:

```
mbed import https://github.com/SigmaDeltaTechnologiesInc/SDT-example-cloud
cd SDT-example-cloud
```

### 1-3. Getting Mbed Cloud credentials

1. Please refer to [here](https://cloud.mbed.com/docs/v1.2/quick-start/connecting-your-device-to-mbed-cloud.html) to get a file called _mbed_cloud_dev_credentials.c_.
2. Copy and overwrite this file to the root folder in your project(SDT-example-cloud).

### 1-4. Configure your connectivity method in _mbed_app.json_ file.

- Ethernet:You cannot do anything. Go to next step.
- Wi-Fi: You should set your Wi-Fi credentials as below.
```
    "target_overrides": {
        "*": {
            [snip]
            "nsapi.default-wifi-ssid"           : "\"your ssid\"",
            "nsapi.default-wifi-password"       : "\"your Password\""
        },
        "SDT64B": {
            "target.network-default-interface-type" : "WIFI",
            "update-client.bootloader-details"      : "0x00007188",
            "update-client.application-details"     : "(40*1024)",
        },
        [snip]
    }
    [snip]
```

### 1-5. Compile

Invoke `mbed compile`, and specify the name of your favorite toolchain (`GCC_ARM`, `ARM`, `IAR`) and your platform. 
For example, for the GCC_ARM and SDT64B:

```
mbed compile -t GCC_ARM -m SDT64B
```

Your PC may take a few minutes to compile your code. 
At the end, you see the following result:

```
[snip]
+------------------+-------+-------+------+
| Module           | .text | .data | .bss |
+------------------+-------+-------+------+
| [fill]           |   112 |     4 | 2496 |
| [lib]\c.a        | 31907 |  2472 |   89 |
| [lib]\gcc.a      |  3168 |     0 |    0 |
| [lib]\misc       |   248 |     8 |   28 |
| [lib]\nosys.a    |    32 |     0 |    0 |
| main.o           |   314 |     0 |  372 |
| mbed-os\drivers  |  1197 |     0 |    0 |
| mbed-os\features |    42 |     0 |  184 |
| mbed-os\hal      |  1669 |     4 |   68 |
| mbed-os\platform |  4503 |   260 |  217 |
| mbed-os\rtos     |  8946 |   168 | 6073 |
| mbed-os\targets  |  9153 |    12 |  409 |
| Subtotals        | 61291 |  2928 | 9936 |
+------------------+-------+-------+------+
Total Static RAM memory (data + bss): 12864 bytes
Total Flash memory (text + data): 64219 bytes

Image: .\BUILD\SDT64B\GCC_ARM\SDT-example-cloud.bin
```

### 1-6. Program your board

1. Connect your mbed device to the computer over USB.
1. Copy the binary file(SDT-example-cloud.bin) to the mbed device.
1. Press the reset button to start the program.

## 2. Communication test using LwM2M
Please refer to [here](https://cloud.mbed.com/guides/connect-device-to-pelion/4?board=SDT64B).
You can test your resources!
![](https://cloud.mbed.com/static/img/guides/connect_device_to_pelion/portal-button-resource-graph.png)

## 3. Troubleshooting

If you have problems, you can review the [documentation](https://os.mbed.com/docs/latest/tutorials/debugging.html) for suggestions on what could be wrong and how to fix it.

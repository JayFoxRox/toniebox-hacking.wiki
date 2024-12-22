Some notes for my adventures with the Toniebox.

## Teddycloud

### Interesting bits

RTNL logging IDs etc.

- https://github.com/toniebox-reverse-engineering/teddycloud/blob/master/src/handler_rtnl.c
- https://github.com/toniebox-reverse-engineering/teddycloud/blob/master/include/handler_rtnl.h

#### Patches

##### CC3200 based box

"The patches are done on the fly by the bootloader"
https://tonies-wiki.revvox.de/docs/custom-firmware/cc3200/hackieboxng-bl/ofw-patches/

##### ESP32 based box

https://github.com/toniebox-reverse-engineering/teddycloud/blob/master/src/esp32.c

At the time of writing there are numerous shortcomings:
- Patching of hostname is done very dangerously by search&replace and not by fixing actual addresses
- Because it uses search&replace, the new hostname must be short; this makes it impossible to use any of my domains as they are too long (you might be able to get a CNAME elsewhere though)
- If tonie were to introduce new hostnames, then the patch might not prevent the box from phoning home (there's at least one unpatched hostname still in the box, even after patching: fcs.tbs.toys which is probably the factory server and it currently resolves to private IP 10.222.0.3)
- It's not possible to patch the port of the HTTPS connection, so if you have a single public IP, it's impossible to host a standard webserver and teddycloud publicly at the same time (although you might be able to hand out the teddycloud cert only, if you detect the client in the TLS handshake.. which may or may not be possible)
- It's not possible to remove the SLIX check

## Toniebox emulation using QEMU

#### ESP32 based box

Documenting the state of the xtensa QEMU and some of my changes:

- Mising I2S
- gpio not traceable as far as I know (I added printf debugging to mine)
- SDMMC seemingly missing from esp32s3 (why?!)
- libgcrypt scanned by config-tool instead of pkg-config which caused trouble on arch linux


## Firmware analysis

#### ESP32 based box

##### Tools

- I use a patched version of https://github.com/tenable/esp32_image_parser
    - You need to use 0x9000 as partition table
    - The ELF stuff struggled, so I removed a lot of the "smarts" in the sections parser
- Ghidra has okish esp32 support

##### Resources

- https://0x04.net/~mwk/doc/xtensa.pdf
- https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf
- https://www.ti.com/de/lit/gpn/trf7962a
- https://tonies-wiki.revvox.de/docs/wiki/general/protocol-analysis/

##### Interesting bits

My box was last OTA updated in early December 2024.

###### ota_0

Unused (all-(xFF)

###### ota_1

Likely the factory version

- At 0x30: v5.233.0
- At 0x50: toniebox-esp32-pd
- At 0x90: v5.0.1-dirty

###### ota_2

Likely the cloud updated version

- At 0x30: v5.233.0
- At 0x50: toniebox-esp32-eu
- At 0x90: v5.0.1-dirty

These are some locations in my partition (take with a grain of salt):

```
        <SYMBOL ADDRESS="42004be4" NAME="0F0F0F0F_DAT_42004be4" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42005304" NAME="_xQueueCreate__probably__PTR_FUN_42005304" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4200af2c" NAME="some_logger_FUN_4200af2c" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4200b140" NAME="some_logger_wrapper_FUN_4200b140" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4200b1ec" NAME="some_trace_or_assert_FUN_4200b1ec" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4200b780" NAME="something_with_tb_task_FUN_4200b780" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42010188" NAME="something_with_sd_task_FUN_42010188" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42012e5c" NAME="sd_task_maybe_FUN_42012e5c" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420136d0" NAME="something_with_rtnl_task_FUN_420136d0" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42014464" NAME="probably_something_which_creates_task_FUN_42014464" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42016d88" NAME="something_with_https_FUN_42016d88" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420170fc" NAME="something_used_to_open_cert_path_FUN_420170fc" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42017250" NAME="probably_creates_https_client_FUN_42017250" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420191f4" NAME="something_with_pcm_handler_FUN_420191f4" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42019b30" NAME="something_with_sd_FUN_42019b30" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42019e38" NAME="something_with_dl2sd_double_buff_FUN_42019e38" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201a1b0" NAME="something_with_pl2iis_double_buf_FUN_4201a1b0" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201a420" NAME="something_with_sd2pl_double_buff_FUN_4201a420" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201acd8" NAME="something_main_FUN_4201acd8" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201b148" NAME="something_with_led_task_FUN_4201b148" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201b19c" NAME="something_with_led_task_FUN_4201b19c" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201bd14" NAME="something_with_nfc_task_FUN_4201bd14" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201c438" NAME="something_with_pl_task_FUN_4201c438" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201d1e0" NAME="something_with_hmi_task_FUN_4201d1e0" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4201dd34" NAME="something_with_dl_task_FUN_4201dd34" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42027d74" NAME="something_which_sets_up_led_gpio_FUN_42027d74" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42029368" NAME="something_with_assets_dir_FUN_42029368" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42029374" NAME="unk_very_slow_FUN_42029374" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420295a8" NAME="something_bsp_adapter_FUN_420295a8" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42029630" NAME="something_gpio_and_bsp_FUN_42029630" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d068" NAME="something_gpio_adapter_FUN_4202d068" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d328" NAME="trf7962a_send_and_receive_probably_FUN_4202d328" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d464" NAME="read_inventory_FUN_4202d464" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d570" NAME="iso15693_get_random_number_FUN_4202d570" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d624" NAME="iso15693_set_password_FUN_4202d624" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d7e4" NAME="iso15693_set_password_wrapper_FUN_4202d7e4" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d7fc" NAME="iso15693_enable_privacy_probably_FUN_4202d7fc" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d918" NAME="check_for_nxp_slix_tag_FUN_4202d918" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4202d9e4" NAME="iso15693_enable_privacy_probably_wrapper_FUN_4202d9e4" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42031674" NAME="something_with_filepath_FUN_42031674" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4203b8a4" NAME="s_module_reset_FUN_4203b8a4" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4203bb04" NAME="sdmmc_host_init__probably__FUN_4203bb04" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4203d3b4" NAME="something_used_for_assets_FUN_4203d3b4" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420421a8" NAME="_strlen_DAT_420421a8" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420421bc" NAME="_strcmp_DAT_420421bc" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42042254" NAME="tcpip_mbox_DAT_42042254" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42042288" NAME="ip_addr_any_type__PTR_DAT_42042288" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420424ec" NAME="dns_table_DAT_420424ec" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420424f0" NAME="dns_requests_DAT_420424f0" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420424f4" NAME="dns_pcbs_DAT_420424f4" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42042528" NAME="_strstr_DAT_42042528" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42044dd0" NAME="lwip_getaddrinfo_FUN_42044dd0" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="42046a88" NAME="tcpip_send_msg_wait_sem_FUN_42046a88" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420471ec" NAME="pbuf_free_FUN_420471ec" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204750c" NAME="pbuf_copy_partial_FUN_4204750c" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204af04" NAME="udp_bind_FUN_4204af04" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204b23c" NAME="udp_connect_FUN_4204b23c" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204b2a8" NAME="udp_remove_FUN_4204b2a8" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204b2dc" NAME="udp_new_FUN_4204b2dc" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204b514" NAME="dhcp_inc_pcb_refcount_FUN_4204b514" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204ba5c" NAME="dhcp_recv_FUN_4204ba5c" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204d7bc" NAME="ipaddr_aton_FUN_4204d7bc" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204ddf0" NAME="sys_sem_signal_FUN_4204ddf0" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204de18" NAME="sys_arch_sem_wait_FUN_4204de18" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204de80" NAME="sys_mbox_post_FUN_4204de80" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204e6fc" NAME="netconn_gethostbyname_FUN_4204e6fc" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204f564" NAME="lwip_netconn_do_gethostbyname_FUN_4204f564" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204f638" NAME="dns_call_found_FUN_4204f638" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204f938" NAME="dns_recv_FUN_4204f938" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="4204fce0" NAME="dns_gethostbyname_FUN_4204fce0" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420acc54" NAME="htons_FUN_420acc54" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420acc68" NAME="ntohl_FUN_420acc68" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420acc94" NAME="lwip_strnicmp_FUN_420acc94" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420acf64" NAME="udp_recv_FUN_420acf64" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
        <SYMBOL ADDRESS="420b30d4" NAME="startup_maybe_FUN_420b30d4" NAMESPACE="" TYPE="global" SOURCE_TYPE="USER_DEFINED" PRIMARY="y" />
```

```
        <COMMENT ADDRESS="4202d9cd" TYPE="pre">Check for NXP SLIX tag
```


stack while printing `TB_OTA` to serial (..maybe..):

```
#0  0x400559e0 in ?? ()
#1  0x4037da7d in ?? ()
#2  0x4037e739 in ?? ()
#3  0x4037d8a7 in ?? ()
#4  0x40376bf3 in ?? ()
#5  0x40376a14 in ?? ()
#6  0x4037c0f2 in ?? ()
#7  0x4203e2bc in ?? ()
#8  0x420b36fa in ?? ()
#9  0x4037d95d in ?? ()
```

during NVS error:

```
Thread 2 received signal SIGINT, Interrupt.
0x40380df5 in ?? ()
(gdb) bt
#0  0x40380df5 in ?? ()
#1  0x40376bbd in ?? ()
#2  0x40376a14 in ?? ()
#3  0x4037c0f2 in ?? ()
#4  0x4203e2bc in ?? ()
#5  0x420b36fa in ?? ()
#6  0x4037d95d in ?? ()
(gdb) info thread 1
  Id   Target Id                    Frame 
  1    Thread 1.1 (CPU#0 [running]) 0x40376bba in ?? ()
(gdb) bt
#0  0x40380df5 in ?? ()
#1  0x40376bbd in ?? ()
#2  0x40376a14 in ?? ()
#3  0x4037c0f2 in ?? ()
#4  0x4203e2bc in ?? ()
#5  0x420b36fa in ?? ()
#6  0x4037d95d in ?? ()
(gdb) info threads
  Id   Target Id                    Frame 
  1    Thread 1.1 (CPU#0 [running]) 0x40376bba in ?? ()
* 2    Thread 1.2 (CPU#1 [running]) 0x40380df5 in ?? ()
```

Execution stops (?) at:

```
^C
Thread 2 received signal SIGINT, Interrupt.
0x4037bd54 in ?? ()
(gdb) info threads
  Id   Target Id                    Frame 
  1    Thread 1.1 (CPU#0 [running]) 0x4037cff5 in ?? ()
* 2    Thread 1.2 (CPU#1 [running]) 0x4037bd54 in ?? ()
(gdb) thread 1
[Switching to thread 1 (Thread 1.1)]
#0  0x4037cff5 in ?? ()
(gdb) bt
#0  0x4037cff5 in ?? ()
#1  0x40379497 in ?? ()
#2  0x40379915 in ?? ()
#3  0x42029962 in ?? ()
#4  0x4201aecd in ?? ()
#5  0x420b3124 in ?? ()
#6  0x4037d95d in ?? ()
(gdb) thread 2
[Switching to thread 2 (Thread 1.2)]
#0  0x4037bd54 in ?? ()
(gdb) bt
#0  0x4037bd54 in ?? ()
#1  0x40375271 in ?? ()
Backtrace stopped: previous frame identical to this frame (corrupt stack?)
```
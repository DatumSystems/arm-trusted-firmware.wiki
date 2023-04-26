The SYSRAM for the STM32MP1x series of microprocessors is a 256 KiB block of internal SAM mapped to the CA7 context at addresses 0x2ffc0000-0x2ffffffff.   This block is used for several purposes by the STMicro Linux distribution and by Datum:
* ROM Code secure peripheral (ST)
* FSBL core 0 execution space (ST)
* OPTEE secure OS execution space (ST)
* SCSI non-secure reserved memory (ST)
* Linux non-secure reserved memory (Datum)




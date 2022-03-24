### ***All items listed are those that were changed from the default BIOS settings, or explicitly need to be set as specified here.***

<details><summary><b> General </b></summary>

#### Boot Sequence: 

- [X] ubuntu 
- [X] Windows Boot Manager

Boot List Option: UEFI

#### Advanced Boot Options:

- [ ] Enable Legacy Option ROMs
- [ ] Enable Attempt Legacy Boot

</details>
    
<details><summary><b> System Configuration </b></summary>

#### Integrated NIC:

- [X] Enable UEFI Network Stack
- [ ] Disabled 
- [X] Enabled 
- [ ] Enabled w/PXE

#### SATA Operation:

- [ ] Disabled 
- [ ] AHCI
- [X] RAID On

#### SATA Drives: All checked

#### PCIE Drives: All checked

#### Smart Reporting:

- [X] Enable SMART Reporting `#( Checks health of drives on POST before an OS boots, to warn users. )`

#### Thunderbolt Adapter Configuration:

- [] Enable Thunderbolt Technology Support

#### USB Powershare:

- [ ] Enable USB Powershare `#( Users shouldn't be attaching devices with their own batteries to charge. )`

#### Memory Map IO above 4GB:

- [X] Memory Map IO above 4GB

#### Miscellaneous Devices:

- [X] Enable PCI Slot
- [ ] Secure Digital (SD) Card Boot 
- [ ] Enable Secure Digital (SD) Card `#( Doubtful that any data is being processed from SD cards. Enable if different. )`
- [ ] Secure Digital (SD) Card Read-Only Mode

#### Intel VMD Technology:

- [X] PCIE0
- [X] PCIE1
- [X] Auto
- [ ] Disabled

</details>

<details><summary><b> Video </b></summary>

#### Primary Video Slot:
    
- [X] Auto
- [ ] Slot 1
- [ ] Slot 2
- [ ] Slot 3
- [ ] Slot 4 *
- [ ] Slot 5
- [ ] Slot 6

 `#( * 'NVIDIA HD Graphics' will be shown on the active slot. Recommended: Slot 4 (see below) )`
    
</details>

<details><summary><b> Security </b></summary>

#### TPM 2.0 Security

- [X] TPM On
- [ ] PPI Bypass for Enable Commands
- [X] PPI Bypass for Disable Commands    `#( Both this and PPI Bypass for Clear Commands are enabled so that an OS cannot subvert the TPM module`
- [X] PPI Bypass for Clear Commands    ` without a user physically present. )`
- [ ] Clear
- [X] Attestation Enable
- [X] Key Storage Enable
- [X] SHA-256
- [X] Enable 
- [ ] Disable

</details>

<details><summary><b> Secure Boot </b></summary>

#### Secure Boot Enable

- [ ] Disabled
- [X] Enabled

</details>

<details><summary><b> Performance </b></summary>

#### RAS Support

- [ ] Enable on Memory Modules
- [ ] Enable on CPU modules
- [ ] Enable on PCIe modules

`#( All disabled for minimum interruptions. Enable if lots of hardware errors, so Dell can assist when necessary. )`

</details>

<details><summary><b> Power Management </b></summary>

#### Wake on LAN

- [ ] Disabled
- [X] LAN Only    `#( Changed away from w/ PXE Boot. No need to attempt to reimage on a WoL, if WoL is needed. If WoL is not needed, disable. )`
- [ ] LAN with PXE Boot

#### Block Sleep

- [X] Block Sleep (S3 State) `#( Enabled so that the OS can't put the machine to sleep. Assumed to be the preference for a high compute machine. )`

</details>

<details><summary><b> Thermal Config </b></summary>

#### Thermal Mode

- [ ] Low
- [X] Auto

`#( The following sliders were adjusted for adequate cooling. The CPU will get hot (80C +) without it. )`

#### PCIe Slot Zone

    + 15  -----------------I---------------------------------------------------------------------------------------
          +0|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||+100

#### CPU/Memory/HDD Zone

    + 25  -----------------------------I---------------------------------------------------------------------------
          +0|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||+100

</details>

<details><summary><b> Virtualization Support </b></summary>

#### Virtualization

- [X] Enable Intel Virtualization Technology
- [X] Enable VT for Direct I/O
- [X] Trusted Execution

`#( All enabled for maximum VM performance and safety, if any VMs happen to be created in either host OS. )`

</details>

<details><summary><b> Advanced configurations </b></summary>

#### PCIe Bus Allocation

- [ ] Default
- [ ] Optimize for Thunderbolt
- [ ] Option1
- [ ] Option2
- [X] Option3 `#( Maximum resources to Slot 4, where the RTX 3080 Ti is currently located. )`

</details>
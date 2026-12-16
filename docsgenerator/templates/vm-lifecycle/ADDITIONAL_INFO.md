<!--- Anything in this file will be appended to the final docs/vm-lifecycle/README.md file --->

### vSphere appliance Secure Boot

To enable EFI Secure Boot before the first power-on of a newly imported Ops Manager appliance, set this option in the VM configuration YAML:

```yaml
opsman-configuration:
  vsphere:
    secure_boot: true
```

With this option, `om` requests virtual hardware version 13 before enabling Secure Boot. Version 13 requires ESXi 6.5 or later, and the provisioning account needs the `VirtualMachine.Config.UpgradeVirtualHardware` privilege. Setting `secure_boot: false` or omitting the key on a later run does not undo the hardware upgrade.

# NGTech Scoop bucket

Install [Scoop](https://scoop.sh/) and add this bucket from PowerShell.

```powershell
scoop bucket add ngtech https://github.com/ngtech/scoop-bucket
scoop install ngtech/virt-manager
```

Open **Virtual Machine Manager** from the Start menu or run `virt-manager` from PowerShell. The manifest installs the portable Windows x64 build for managing remote libvirt hosts. The build is unsigned.

See the [virt-manager for Windows project](https://github.com/ngtech/virt-manager-windows) for connection setup, supported features, and corresponding source.

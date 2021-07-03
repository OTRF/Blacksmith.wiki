Windows Servers

```
az vm image list --offer "WindowsServer" --publisher "MicrosoftWindowsServer" -o table --location eastus --all
```

```
az vm image list --offer "WindowsServer" --publisher "MicrosoftWindowsServer" --sku "2019-Datacenter" -o table --location eastus --all
```

Ubuntu Servers

```
az vm image list --offer "UbuntuServer" --publisher "Canonical" -o table --location eastus --all
```

```
az vm image list --offer "UbuntuServer" --publisher "Canonical" --sku "18.04-LTS" -o table --location eastus --all
```
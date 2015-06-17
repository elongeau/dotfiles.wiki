# Gérer une VM avec la ligne de commande 

> avec cygwin sur Windows

```bash
alias VBoxHeadless='/cygdrive/c/Program\ Files/Oracle/VirtualBox/VBoxHeadless.exe'
alias VBoxManage='/cygdrive/c/Program\ Files/Oracle/VirtualBox/VBoxManage.exe'
alias vm-start='VBoxHeadless -s "ubuntu LVM"&'
alias vm-stop='VBoxManage controlvm "ubuntu LVM" poweroff'
```
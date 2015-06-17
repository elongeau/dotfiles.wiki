# Gérer une VM avec la ligne de commande 

> avec cygwin sur Windows

```bash
VBOX_HOME=/cygdrive/c/Program\ Files/Oracle/VirtualBox
VM_UBUNTU="ubuntu LVM"
alias VBoxHeadless='$VBOX_HOME/VBoxHeadless.exe'
alias VBoxManage='$VBOX_HOME/VBoxManage.exe'
alias vm-start='VBoxHeadless -s "$VM_UBUNTU"&'
alias vm-stop='VBoxManage controlvm "$VM_UBUNTU" poweroff'
```
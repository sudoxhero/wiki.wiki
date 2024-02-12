Reboot o sistema e acesse o GRUB com "e"

Encontre a linha que inicia linux e vá para o final da linha 

Adicione o seguinte parâmetro: rd.break no final da linha

Pressione Ctrl-X para iniciar

No prompt digite 
```
mount -o remount,rw /sysroot
chroot /sysroot
passwd
-> input new password twice.
```

Execute o seguinte comando para relabel SELinux e reboot
```
touch /.autorelabel
exit
exit
```

Reboot e faça login com a nova senha.
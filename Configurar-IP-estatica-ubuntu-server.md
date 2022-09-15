Pasos para configurar IP estatica en ubuntu server

1. Terminal con permisos root
2. Backup del archivo de configuracion original
> cp /etc/netplan/00-installer-config.yaml /root/00-installer-config.yaml.org
3. Modificar y configurar el archivo yaml del netplan
> nano /etc/netplan/00-installer-config.yaml.org

`network:`
`   ethernets:`
`      eth0: [xxx.xxx.xxx.xxx/xx]`
`      routes: `
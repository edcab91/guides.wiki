Pasos para configurar IP estatica en ubuntu server

1. Terminal con permisos root
2. Backup del archivo de configuracion original
> cp /etc/netplan/00-installer-config.yaml /root/00-installer-config.yaml.org
3. Modificar y configurar el archivo yaml del netplan
> nano /etc/netplan/00-installer-config.yaml.org

<img width="391" alt="Captura de Pantalla 2022-09-15 a la(s) 12 43 09" src="https://user-images.githubusercontent.com/88513110/190448092-fdfe83ff-613d-4630-9d4f-92d25ac07e21.png">

4. 
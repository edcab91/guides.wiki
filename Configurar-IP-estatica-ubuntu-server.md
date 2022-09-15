Pasos para configurar IP estatica en ubuntu server

1. Terminal con permisos root
2. Backup del archivo de configuracion original
> cp /etc/netplan/00-installer-config.yaml /root/00-installer-config.yaml.org
3. Modificar y configurar el archivo yaml del netplan
> nano /etc/netplan/00-installer-config.yaml.org

4. Realizar lo cambios ejemplificados en la siguiente imagen:

<img width="804" alt="Captura de Pantalla 2022-09-15 a la(s) 15 21 25" src="https://user-images.githubusercontent.com/88513110/190480653-46c85954-789f-47ba-adc7-fdc01576a901.png">


5.sudo netplan apply

Mas informacion: [https://netplan.io/examples/](https://netplan.io/examples/)


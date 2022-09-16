Instrucciones para conectarnos a servidor reemoto sin escribir contraseñas. Este tutorial es utiliza conexiones SSH, generado clave publica y privada RSA en la pc desde la cual queremos conectarnos, y copiando la misma en la pc destino.

1. Verificar si la PC desde la que nos conectamos ya tiene generada la clave publica RSA

`ls -al ~/.ssh/id_*.pub`
    > Si la clave no esxiste veremos  un mensaje como el siguiente:

`ls: cannot access /users/appsadm/.ssh/id_*.pub: No such file or directory`

*Opcional - Si la clave ya existe podemos generar un backup de dicha llave. 


2. Si la clave no existe, generamos una nueva:
> Clave con cifrado por defecto:

`ssh-keygen -t rsa`

> Clave con cifrado fuerte:

`ssh-keygen -t rsa -b 4096`

> La clave se guardara en: 

`.ssh/id_rsa.pub`

3. Copia nuestra llave publica en el host destino: 

`ssh-copy-id remote_username@remote_IP_Address`

4. Ya podemos conectarnos sin claves, siempre que nos conectemos desde el host donde generamos nuestra clave. En el caso de que el paso anterior se haya ejecutado con problemas podemos probar las siguientes opciones: 

`cat ~/.ssh/id_rsa.pub | ssh remote_username@remote_ip_address "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`

`*Copiar la llave manualmente`

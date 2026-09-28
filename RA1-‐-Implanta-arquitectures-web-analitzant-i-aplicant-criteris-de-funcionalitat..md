Jinying Chen, DAW2 Ins Caparrella.

Apartats:
> * Instal·lació de l'entorn pel servidor Web
> * Instal·lació del servidor web Nginx

# Instal·lar de l'entorn pel servidor Web
##  Pasos a seguir per la instal·lació de l'entorn pel servidor Web.
En aquest apartat farem la instal·lació d'un Ubuntu Server a una maquina vistual (VMware). <br>
En el meu cas la verció de la ISO és la "
[Ubuntu Live Server 24.04](https://releases.ubuntu.com/noble/)", i amb la verció VMware Workstation Pro 26H1 de maquina virtual.

### Requisits del sistema

> * Memòria RAM: 2 GB mínim (recomanats 4 GB).
> * Emmagatzematge: 20 GB de disc dur.
> * Processador: CPU de 64 bits (arquitectura AMD64 / x86_64).
> * Memòria USB: 4 GB o més per crear el medi d'instal·lació.

###  Pasos a destacar per fer la instal·lació

> * **Boot:** Selecciona `Try or Install Ubuntu Server`.<br>
> * **Actualització:** Si es demana, tria `Update to the new installer`.<br>
> * **Emmagatzematge:** Selecciona `Use an entire disk`. <br>
> * **Perfil d'usuari:** Crea el teu usuari administrador i contrasenya.<br>
> * **Accés Remot:** A la pantalla de configuració de SSH, marca la casella `[X] Install OpenSSH server`.<br>
> * **Finalitzar:** Un cop acabi el procés de fons, prem `Reboot Now` i clica **Enter** quan demani retirar el mitjà d'instal·lació.<br>


## Pasos per la instal·lació del Docker
Per fer la instal·lació del docker al ubuntu server s'ha de fer servir les seguents comandes:
> * **Actualitzar els paquets:** Utilitzan `sudo apt update` i `sudo apt upgrade -y`. <br>
> * **Instal·lar Docker:** Amb la comanda `sudo apt install docker.io -y`.<br>
> * **Estats el servei:** <br>
>       - **Per saber el estat:** `sudo systemctl status docker`.<br>
>       - **Per iniciar el estat:** `sudo systemctl enable docker`.<br>
>       - **Per parar el estat:** `sudo systemctl stop docker.socket`.




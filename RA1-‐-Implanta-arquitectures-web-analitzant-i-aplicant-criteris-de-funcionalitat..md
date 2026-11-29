Jinying Chen, DAW2 Ins Caparrella.

Apartats:
> * [Instal·lació de l'entorn del servidor web](#installació-de-lentorn-del-servidor-web)
> * [Instal·lació de Docker](#passos-per-a-la-installació-de-docker)
> * [Instal·lació de Nginx](#passos-per-a-la-installació-de-nginx)
> * [Instal·lació de Portainer](#passos-per-a-la-installació-de-portainer)
> * [Instal·lació de MySQL + phpMyAdmin a Portainer](#passos-per-a-la-installació-de-mysql--phpmyadmin-a-portainer)

# Instal·lació de l'entorn del servidor web

## Passos a seguir per a la instal·lació de l'entorn del servidor web

En aquest apartat farem la instal·lació d'un Ubuntu Server en una màquina virtual (VMware).

En el meu cas, la versió de la ISO és [Ubuntu Server 24.04](https://releases.ubuntu.com/noble/) i la versió de VMware Workstation Pro és la 26H1.

### Requisits de la màquina virtual

> * Memòria RAM: 2 GB mínim (recomanats 4 GB).
> * Emmagatzematge: 20 GB de disc dur.
> * Processador: CPU de 64 bits (arquitectura AMD64 / x86_64).
> * Xarxa: adaptador en mode **Bridged** (o NAT) perquè el servidor sigui accessible des de l'equip amfitrió.

### Passos a destacar per fer la instal·lació

> * **Boot:** Selecciona `Try or Install Ubuntu Server`.
> * **Actualització:** Si es demana, tria `Update to the new installer`.
> * **Emmagatzematge:** Selecciona `Use an entire disk`.
> * **Perfil d'usuari:** Crea el teu usuari administrador i la contrasenya.
> * **Accés remot:** A la pantalla de configuració d'SSH, marca la casella `[X] Install OpenSSH Server`.
> * **Finalitzar:** Un cop acabi el procés de fons, prem `Reboot Now` i prem **Enter** quan demani retirar el mitjà d'instal·lació.

### Obtenir la IP del servidor

Un cop iniciada la sessió, consulta la IP del servidor (la farem servir més endavant com a `IP_DEL_SERVIDOR`):

```bash
ip a
```

## Passos per a la instal·lació de Docker

Per fer la instal·lació de Docker a Ubuntu Server s'han d'utilitzar les següents comandes:

> * **Eliminar els paquets conflictius** (si no n'hi ha cap instal·lat, és normal que doni un avís):

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

> * **Afegir la clau GPG oficial de Docker:**

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

> * **Afegir el repositori a les fonts d'APT:**

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

```bash
sudo apt update
```

> * **Instal·lar l'última versió:**

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

> * **Comprovar que funciona:**

```bash
sudo docker run hello-world
```

> * **[Opcional] Fer servir Docker sense `sudo`:** afegeix el teu usuari al grup `docker` i després tanca la sessió i torna a entrar.

```bash
sudo usermod -aG docker $USER
```

> Si no fas aquest pas, totes les comandes `docker` d'aquesta guia s'han d'executar amb `sudo`.

### Gestió del servei

| Acció | Comanda |
|---|---|
| Veure l'estat | `sudo systemctl status docker` |
| Iniciar el servei | `sudo systemctl start docker` |
| Aturar el servei | `sudo systemctl stop docker docker.socket` |
| Reiniciar el servei | `sudo systemctl restart docker` |
| Iniciar automàticament en arrencar | `sudo systemctl enable docker` |

## Passos per a la instal·lació de Nginx

Passos a seguir per a la instal·lació de Nginx amb Docker en un Ubuntu Server:

> * Crear el directori del projecte i entrar-hi:

```bash
sudo mkdir -p /opt/nginx-server
cd /opt/nginx-server
```

> * Crear el directori on aniran els fitxers de la web:

```bash
sudo mkdir -p html
```

> * Crear una pàgina d'inici (si la carpeta `html` és buida, Nginx mostrarà un error **403 Forbidden**):

```bash
echo "<h1>Hola des de Nginx!</h1>" | sudo tee html/index.html
```

> * Crear l'arxiu `docker-compose.yml`:

```bash
sudo nano docker-compose.yml
```

> * Dins de l'arxiu introduir el següent:

```yaml
services:
  web:
    image: nginx:latest
    container_name: nginx-web
    ports:
      - "80:80"
    restart: always
    volumes:
      - ./html:/usr/share/nginx/html
```

> * Finalment, executar:

```bash
sudo docker compose up -d
```

> * Per comprovar-ho, obre al navegador:

```text
http://IP_DEL_SERVIDOR
```

## Passos per a la instal·lació de Portainer

A continuació els passos a seguir per a la instal·lació de Portainer:

> * Crear el directori i entrar-hi:

```bash
sudo mkdir -p /opt/portainer
cd /opt/portainer
```

> * Crear l'arxiu `docker-compose.yml`:

```bash
sudo nano docker-compose.yml
```

> * Dins de l'arxiu introduir el següent:

```yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: always
    ports:
      - "9443:9443"
      - "8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
    driver: local
```

> * Desar i executar:

```bash
sudo docker compose up -d
```

> * Per entrar-hi, cal anar al navegador i introduir (el navegador avisarà que el certificat no és de confiança; és normal, accepta-ho):

```text
https://IP_DEL_SERVIDOR:9443
```

> * La primera vegada s'ha de crear l'usuari administrador en **menys de 5 minuts**. Si passa el temps, cal reiniciar el contenidor:

```bash
sudo docker restart portainer
```

> * Si la teva versió de Portainer demana un *setup token*, el pots obtenir amb:

```bash
sudo docker logs portainer | grep setup_token
```

> * **[EXTRA] Restablir la contrasenya de l'administrador** (no es recupera la contrasenya antiga, se'n genera una de nova que surt per pantalla):

```bash
sudo docker stop portainer
sudo docker run --rm -v portainer_portainer_data:/data portainer/helper-reset-password
sudo docker start portainer
```

## Passos per a la instal·lació de MySQL + phpMyAdmin a Portainer

MySQL i phpMyAdmin s'han de posar al **mateix stack**: així comparteixen xarxa i phpMyAdmin pot trobar MySQL pel nom del servei (`mysql`).

> * Anem a l'apartat **Stacks** → **+ Add stack** → introduïm el nom (en aquest cas, `mysql`), a l'apartat **Web editor** enganxem el següent i cliquem **Deploy the stack**:

```yaml
services:
  mysql:
    image: mysql:8.4
    container_name: mysql-container
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: contrasenya_segura
      MYSQL_DATABASE: my_database
    volumes:
      - mysql_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin
    restart: always
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    ports:
      - "8080:80"
    depends_on:
      - mysql

volumes:
  mysql_data:
```

> Canvia `contrasenya_segura` per una contrasenya pròpia. No cal publicar el port 3306, perquè phpMyAdmin hi accedeix per la xarxa interna de l'stack.

> * Si tot ha anat bé, accedim a phpMyAdmin amb la IP del servidor, introduïm l'usuari `root` i la contrasenya que hem posat a `MYSQL_ROOT_PASSWORD`:

```text
http://IP_DEL_SERVIDOR:8080
```

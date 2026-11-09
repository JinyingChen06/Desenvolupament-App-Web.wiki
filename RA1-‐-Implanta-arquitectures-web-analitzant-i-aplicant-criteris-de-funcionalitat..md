Jinying Chen, DAW2 Ins Caparrella.
Apartats:
> * Instal·lació de l'entorn del servidor web
> * Instal·lació del servidor web Nginx

# Instal·lació de l'entorn del servidor web

## Passos a seguir per a la instal·lació de l'entorn del servidor web

En aquest apartat farem la instal·lació d'un Ubuntu Server en una màquina virtual (VMware).

En el meu cas, la versió de la ISO és [Ubuntu Server 24.04](https://releases.ubuntu.com/noble/) i la versió de VMware Workstation Pro és la 26H1.

### Requisits del sistema

> * Memòria RAM: 2 GB mínim (recomanats 4 GB).
> * Emmagatzematge: 20 GB de disc dur.
> * Processador: CPU de 64 bits (arquitectura AMD64 / x86_64).
> * Memòria USB: 4 GB o més per crear el medi d'instal·lació.

### Passos a destacar per fer la instal·lació

> * **Boot:** Selecciona `Try or Install Ubuntu Server`.
> * **Actualització:** Si es demana, tria `Update to the new installer`.
> * **Emmagatzematge:** Selecciona `Use an entire disk`.
> * **Perfil d'usuari:** Crea el teu usuari administrador i la contrasenya.
> * **Accés remot:** A la pantalla de configuració d'SSH, marca la casella `[X] Install OpenSSH Server`.
> * **Finalitzar:** Un cop acabi el procés de fons, prem `Reboot Now` i clica **Enter** quan demani retirar el mitjà d'instal·lació.

## Passos per a la instal·lació de Docker

Per fer la instal·lació de Docker a Ubuntu Server s'han d'utilitzar les següents comandes:

> * **Eliminar els paquets conflictius:**

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

> * **Comandes per fer la instal·lació de Docker:**

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

> * **Afegeix el repositori a les fonts d'APT:**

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

> **Estats del servei:**

>   * **Per saber l'estat:**
```bash
 sudo systemctl status docker
```
>   * **Per iniciar el servei:** 
```bash
 sudo systemctl enable docker
```
>   * **Per aturar el servei:** 
```bash
 sudo systemctl stop docker.socket
```

## Passos per a la instal·lació de Nginx

Passos a seguir per a la instal·lació de Nginx en un Ubuntu Server:

> * Crear el directori:

```bash
sudo mkdir -p /opt/nginx-server
```

> * A continuació, des del directori:

```bash
cd /opt/nginx-server
```

> * Després, crear el directori:

```bash
sudo mkdir -p html
```

> * Crear l'arxiu:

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
      - "443:443"
    restart: always
    volumes:
      - ./html:/usr/share/nginx/html
```

> * Finalment, executar:

```bash
docker compose up -d
```

## Passos per a la instal·lació de Portainer

A continucació els passos a seguir per a la instal·lació de Portainer:

> * Crear el directorio:

```bash
sudo mkdir -p /opt/portainer
```

> * Entrem al directori:

```bash
cd /opt/portainer
```

> * Creem el arxiu docker-compose.yml i introduim lo seguent;

```bash
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: always
    ports:
      - "9443:9443"
      - "8000:8000"
      - "9000:9000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
    driver: local
```

> * Guardem i executem:

```bash
docker compose up -d
```

> * Per poder entrar seria hanar al navegador i introduir:

```bash
https://[IP_DEL_SERVIDOR]:9443
```

> * I per optenir el token has de executar:

```bash
sudo docker logs portainer | grep setup_token 
```

> * [EXTRA] Per poder obtenir la contrasenya una altra vegada:

```bash
sudo docker run --rm -v portainer_portainer_data:/data portainer/helper-reset-password
```

## Passos per a la instal·lació de MySQL + phpMyAdmin en Portainer
> * Vamos al apartado de Stacks -> "+ Add stack" -> introducimos el nombre, en este caso es "mysql" y en el apartado de "Web editor" pegamos lo siguiente y le damos a "Deploy the stack":

```bash
services:
  mysql:
    image: mysql:latest
    container_name: mysql-container
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: contraseña_segura
      MYSQL_DATABASE: my_database
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```
> * A continuación vamos a hacer lo mismo para phpMyAdmin, en el apartado de nombre ponemos "phpmyadmin", en "Web editor" lo siguiente y le damos a "Deploy the stack":

```bash
services:
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin
    restart: always
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    ports:
      - "8080:80"
```

> * Si todo ha ido bien, vamos con nuestra IP al phpMyAdmin, introducimos el nombre de usuario y la contraseña y podremos acceder:

```bash
http://IP_DEL_SERVIDOR:8080
```
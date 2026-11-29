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
<img width="593" height="180" alt="image" src="https://github.com/user-attachments/assets/f55f1ac6-1254-4a38-91a9-def41dbdbc5c" />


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

## Passos per a la instal·lació de PHP-FPM

En acabar, hauríem de tenir aquesta estructura:

<img width="752" height="361" alt="image" src="https://github.com/user-attachments/assets/5da20fd1-8f22-4265-b574-fb6a6b11dafd" />

> MySQL i phpMyAdmin no tenen carpeta a `/opt` perquè els hem creat com a **stack de Portainer**.

### 1. Crear una xarxa compartida

```bash
sudo docker network create xarxa-web
```

### 2. Afegir MySQL i phpMyAdmin a la xarxa


A Portainer, **Stacks** → `mysql` → **Editor**, afegeix la xarxa i clica **Update the stack**:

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
    networks:
      - xarxa-web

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
    networks:
      - xarxa-web

volumes:
  mysql_data:

networks:
  xarxa-web:
    external: true
```

### 2. Passar el codi al servidor

Des de Windows (PowerShell):

```powershell
Expand-Archive "$env:USERPROFILE\Downloads\pg exemple1.zip" -DestinationPath "$env:USERPROFILE\Downloads"
scp -r "$env:USERPROFILE\Downloads\pg exemple1" usuari@IP_DEL_SERVIDOR:~/pg-exemple1
```

### 3. Crear la base de dades

Edita `~/pagina-exemple/init.sql` i canvia la contrasenya de `app_user` per `contrasenya_segura`:

```sql
CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY 'contrasenya_segura';
```

Després, a phpMyAdmin (com a `root`) → pestanya **SQL**, enganxa el contingut de `init.sql` i executa'l.

### 4. Contenidor PHP

```bash
sudo mkdir -p /opt/php/src
sudo cp -r ~/pagina-exemple/backend/. /opt/php/src/
sudo mv /opt/php/src/.env /opt/php/.env
cd /opt/php
```

**Dockerfile:**

```bash
sudo nano Dockerfile
```

```dockerfile
FROM php:8.3-fpm
RUN docker-php-ext-install pdo pdo_mysql mysqli
```

**.env** (substitueix tot el contingut; la contrasenya ha de ser la mateixa que a `init.sql`):

```bash
sudo nano .env
```

```text
DB_HOST=mysql-container
DB_NAME=app_db
DB_USER=app_user
DB_PASS=contrasenya_segura
```

```bash
sudo chmod 600 .env
```

**docker-compose.yml:**

```bash
sudo nano docker-compose.yml
```

```yaml
services:
  php:
    build:
      context: .
    container_name: php-fpm
    restart: always
    env_file:
      - .env
    volumes:
      - ./src:/var/www/backend
    networks:
      - xarxa-web

networks:
  xarxa-web:
    external: true
```

```bash
sudo docker compose up -d --build
```

### 5. Configurar Nginx

```bash
sudo cp -r ~/pg-exemple1/frontend/. /opt/nginx-server/html/
cd /opt/nginx-server
```

**default.conf:**

```bash
sudo nano default.conf
```

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        alias /var/www/backend/;
        try_files $uri =404;

        location ~ \.php$ {
            fastcgi_pass php-fpm:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $request_filename;
        }
    }
}
```

**docker-compose.yml:**

```bash
sudo nano docker-compose.yml
```

```yaml
services:
  web:
    image: nginx:latest
    container_name: nginx-web
    ports:
      - "80:80"
    restart: always
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ../php/src:/var/www/backend:ro
      - ./default.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - xarxa-web

networks:
  xarxa-web:
    external: true
```

```bash
sudo docker compose up -d --force-recreate
```
Dona permisos de lectura als fitxers copiats (si no, la pàgina surt en blanc):

```bash
sudo chmod -R a+rX /opt/nginx-server/html /opt/php/src
```

### 6. Crear el nostre usuari

Al servidor, executa aquestes dues comandes a la mateixa terminal. La primera genera el hash de la contrasenya i la segona crea l'usuari a la taula `usuarios`:

```bash
HASH=$(sudo docker exec php-fpm php -r 'echo password_hash("contrasenya_segura", PASSWORD_DEFAULT);')
```

```bash
sudo docker exec mysql-container mysql -uroot -pcontrasenya_segura -e "INSERT INTO app_db.usuarios (usuario, email, password_hash) VALUES ('jinying', 'jinying@example.com', '$HASH') AS nou ON DUPLICATE KEY UPDATE password_hash = nou.password_hash;"
```

Obre `http://IP_DEL_SERVIDOR`, inicia sessió amb `jinying` / `contrasenya_segura` i apareixerà el missatge de benvinguda.


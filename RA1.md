# Pt3 - Instal·lació del sistema operatiu Ubuntu Server + Docker

## Informació de la Màquina Virtual

Configuració del maquinari assignat a VMware:

| Component | Configuració |
| :--- | :--- |
| **Memòria RAM** | 4 GB |
| **Processadors** | 2 nuclis |
| **Disc dur (SCSI)** | 40 GB |

## Instal·lació del Sistema Operatiu

1. **Xarxa i Proxy:** Deixa la configuració de xarxa per DHCP i continua sense proxy (La ip la posaré després).
2. **Disc:** Acceptar el particionat per defecte.
3. **Configuració del perfil:**
   * **Your name:** `Ricardo Pinto Mendes`
   * **Your server's name:** `rpinto`
   * **Pick a username:** `rpinto-server`
4. **Configuració SSH:**
   * Casella **Install OpenSSH server** marcada.
5. **Paquets destacats:** No he sel·leccionat cap per mantenir la instal·lació neta.

## Configuració de Xarxa Estàtica (Netplan)

1. Editar el fitxer de configuració de xarxa:
   ```bash
   sudo nano /etc/netplan/00-installer-config.yaml
2. Aplicar la següent configuració estàtica per a la interfície `ens33`:

> ### 📄 `/etc/netplan/00-installer-config.yaml`
> ```yaml
> network:
>   version: 2
>   renderer: networkd
>   ethernets:
>     ens33:
>       dhcp4: false
>       addresses:
>         - 192.168.202.130/24
>       routes:
>         - to: default
>           via: 192.168.202.2
>       nameservers:
>         addresses:
>           - 1.1.1.1
>           - 8.8.8.8
> ```

3. Aplicar els canvis:
   ```bash
   sudo netplan apply
   ```

4. Comprovar la connexió remota per SSH des de l'equip amfitrió:
   ```bash
   ssh rpinto-server@192.168.202.130
## Instal·lació de Docker Engine

Instal·lació de Docker Engine i Docker Compose a través del repositori oficial d'Ubuntu.

### 1. Neteja de paquets previs
Comprovació i eliminació de possibles paquets conflictius o no oficials:
```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

### 2. Configuració del repositori oficial
Instal·lació dels certificats necessaris, descàrrega de la clau GPG oficial i registre del repositori APT:
```bash
# Instal·lar eines i dependències bàsiques
sudo apt update
sudo apt install -y ca-certificates curl

# Registrar la clau GPG de Docker
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Afegir la font del repositori
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF "${UBUNTU_CODENAME:-$VERSION_CODENAME}") ### $(. $(dpkg $USER && --print-architecture) -aG -y /etc/apt/keyrings/docker.asc /etc/os-release 3. 4. 5. Afegir Architectures: CLI, Components: Docker, EOF Execució Instal·lació Permisos Signed-By: Suites: Types: URIs: Verificació ``` ```` ```bash `docker` `sudo`: actual al amb apt components connectors containerd containerd.io contenidor de deb del descàrrega domini: docker docker-buildx-plugin docker-ce docker-ce-cli docker-compose-plugin echo el els funcionament grup hello-world https://download.docker.com/linux/ubuntu i imatge install interactuar interfície l'execució l'usuari la motor necessaris: newgrp oficial per poder post-instal·lació privilegis prova run sense stable sudo update usermod validar>
```
# Pt4 - Instal·lar servidor web Nginx


Passos per configurar i aixecar un servei web Nginx amb persistència de dades local mitjançant Docker Compose.

---

### 1. Preparació de l'entorn de treball

Creació de l'estructura de directoris a `/opt` per allotjar la configuració i els fitxers web:

```bash
# Crear el directori del projecte i accedir-hi
sudo mkdir -p /opt/nginx-server
cd /opt/nginx-server

# Crear el directori per al contingut HTML
sudo mkdir -p html
```

---

### 2. Configuració de Docker Compose

Creació del fitxer de definició del servei:

```bash
sudo nano docker-compose.yml
```

Contingut del fitxer `yml`:

> ### 📄 `docker-compose.yml`
> ```yaml
> services:
>   web:
>     image: nginx:latest
>     container_name: nginx-web
>     ports:
>       - "80:80"
>       - "443:443"
>     restart: always
>     volumes:
>       - ./html:/usr/share/nginx/html
> ```

---

### 3. Posada en marxa i verificació

Aixecar el contenidor en segon pla:

```bash
docker compose up -d
```

Comprovació de l'estat del contenidor en execució:

```bash
docker compose ps
```

---

### 4. Publicació de Contingut Web (SFTP)

Per desplegar la pàgina web al servidor Nginx mitjançant el volum compartit:

1. **Connexió per SFTP amb FileZilla:**
   * **Servidor:** `sftp://192.168.202.130`
   * **Nom d'usuari:** `rpinto-server`
   * **Contrasenya**
   * **Port:** `22`

2. **Pujada dels fitxers:**
   * Des de l'equip local es transfereix el fitxer `index.html` cap al directori remot `/opt/nginx-server/html`.

3. **Comprovació al navegador:**
   * S'accedeix a la URL `http://192.168.202.130` des del navegador per verificar que Nginx serveix correctament el document HTML.

# Pt5 - Instal·lar Portainer

Desplegament de l'eina de gestió gràfica Portainer mitjançant Docker Compose.

---

### 1. Preparació de l'entorn de treball

Creació del directori destinat a Portainer:

```bash
# Crear el directori i accedir-hi
sudo mkdir -p /opt/portainer
cd /opt/portainer
```

---

### 2. Configuració de Docker Compose

Creació del fitxer de definició del servei:

```bash
sudo nano docker-compose.yml
```

Contingut del fitxer `docker-compose.yml`:

> ### 📄 `docker-compose.yml`
> ```yaml
> services:
>   portainer:
>     image: portainer/portainer-ce:latest
>     container_name: portainer
>     restart: always
>     ports:
>       - "9443:9443"
>       - "8000:8000"
>       - "9000:9000"
>     volumes:
>       - /var/run/docker.sock:/var/run/docker.sock
>       - portainer_data:/data
>
> volumes:
>   portainer_data:
>     driver: local
> ```

**Explicació dels volums configurats:**
* `/var/run/docker.sock:/var/run/docker.sock`: Socket local de Docker. Proporciona accés directe al domini per gestionar contenidors, imatges i xarxes des de la interfície gràfica.
* `portainer_data:/data`: Volum persistent gestionat per Docker on s'emmagatzemen les dades d'usuaris, claus i configuracions internes de Portainer.

---

### 3. Posada en marxa i obtenció del Token

Aixecar el contenidor:

```bash
docker compose up -d
```

Per completar el registre inicial, Portainer requereix un *setup token* de seguretat generat durant l'arrencada. Per obtenir-lo des dels registres:

```bash
docker logs portainer | grep setup_token
```

---

### 4. Configuració inicial des del navegador

1. Accedir mitjançant el navegador a través de connexió segura HTTPS:
   ```text
   https://192.168.202.130:9443
   ```
2. Definir l'usuari administrador inicial (`admin`) i la contrasenya.
3. Introduir el **Setup token** obtingut prèviament .
4. Clicar a **Create user** per finalitzar la configuració inicial de l'entorn.

---

# Pt6 - Instal·lar MySQL + phpMyAdmin + Crear xarxa

En aquesta pràctica s'ha creat una xarxa interna de Docker mitjançant la interfície de Portainer per comunicar un servidor de base de dades MySQL i una interfície web de phpMyAdmin.

---

## 1. Creació de la xarxa (BD_network)

1. En el menú lateral de Portainer, s'ha accedit a **Networks** i s'ha premut a **+ Add network**.
2. **Name:** `BD_network`
3. **Driver:** `bridge`
4. S'ha premut el botó **Create the network**.

---

## 2. Configuració del contenidor MySQL (mysql-container)

1. Des de la secció **Containers** > **+ Add container**, s'han configurat els paràmetres principals:
   * **Name:** `mysql-container`
   * **Image:** `mysql:latest`
   * **Network ports configuration:** Host `3306` $\rightarrow$ Container `3306`
2. A la secció inferior (**Advanced container settings**):
   * **Volumes:** S'ha mapejat la ruta interna `/var/lib/mysql` cap a un volum de tipus **Volume** anomenat `mysql_data`.
   * **Network:** S'ha seleccionat la xarxa personalitzada `BD_network`.
   * **Env (Environment variables):**
     * `MYSQL_ROOT_PASSWORD`: `la_meva_contrasenya_root_molt_segura`
     * `MYSQL_DATABASE`: `my_database`
   * **Restart policy:** `Always`
3. S'ha premut el botó **Deploy the container**.

---

## 3. Configuració del contenidor phpMyAdmin (phpmyadmin)

1. Tornant a **Containers** > **+ Add container**, s'ha configurat el segon servei:
   * **Name:** `phpmyadmin`
   * **Image:** `phpmyadmin/phpmyadmin`
   * **Network ports configuration:** Host `8080` $\rightarrow$ Container `80`
2. A la secció inferior (**Advanced container settings**):
   * **Network:** S'ha seleccionat la mateixa xarxa `BD_network`.
   * **Env (Environment variables):**
     * `PMA_HOST`: `mysql-container` *(apuntant directament al Name del contenidor MySQL)*
     * `PMA_PORT`: `3306`
   * **Restart policy:** `Always`
3. S'ha premut el botó **Deploy the container**.

---

## 4. Connexió del contenidor Nginx a la xarxa (BD_network)

Per permetre la comunicació entre el servidor web Nginx previ i la nova xarxa:

1. Des del menú **Containers**, s'ha accedit al contenidor de Nginx (`nginx-web`).
2. S'ha baixat fins a la secció **Connected Networks**.
3. A l'apartat **Join a network**, s'ha seleccionat la xarxa `BD_network` al desplegable.
4. S'ha premut el botó **Join Network** per vincular el contenidor a la xarxa.

<img src="https://github.com/user-attachments/assets/8d4c8b1e-7068-4683-a42a-9e748069a72e" width="650" alt="Connect Networks" />

---

## 5. Verificació de la xarxa i contenidors connectats

S'ha Accedit als detalls de la xarxa `BD_network` des del menú **Networks** per comprovar que tots tres contenidors estan connectats correctament a la mateixa subxarxa (`172.20.0.0/16`):

* `phpmyadmin` (IP `172.20.0.3/16`)
* `mysql-container` (IP `172.20.0.2/16`)
* `nginx-web` (IP `172.20.0.4/16`)

<img src="https://github.com/user-attachments/assets/3182f5ab-5c39-430a-8a55-473b762f992f" width="650" alt="Connected Networks" />

---

## 6. Comprovació d'accés i funcionament

1. S'ha accedit des del navegador web a l'adreça `http://192.168.202.130:8080`.
2. S'ha iniciat sessió amb l'usuari `root` i la contrasenya definida (`la_meva_contrasenya_root_molt_segura`).
3. S'ha verificat la connexió correcta amb el servidor MySQL i la presència de la base de dades `my_database` creada automàticament al menú lateral esquerre de phpMyAdmin.
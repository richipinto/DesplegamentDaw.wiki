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
   sudo nano /etc/netplan/50-cloud-init.yaml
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
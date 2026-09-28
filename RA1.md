# Pt3 - Instal·lació del sistema operatiu Ubuntu Server + Docker

## Informació de la Màquina Virtual

Configuració del maquinari assignat a VMware:

| Component | Configuració |
| :--- | :--- |
| **Memòria RAM** | 4 GB |
| **Processadors** | 2 nuclis |
| **Disc dur (SCSI)** | 40 GB |
| **Adaptador de xarxa** | NAT |
| **Controlador USB** | Present |
| **Targeta de so** | Detecció automàtica |
| **Pantalla** | Detecció automàtica |

## Instal·lació del Sistema Operatiu

1. **Xarxa i Proxy:** Deixa la configuració de xarxa per DHCP i continua sense proxy (La ip la posaré després).
2. **Disc:** Accepta el particionat per defecte.
3. **Configuració del perfil:**
   * **Your name:** `Ricardo Pinto Mendes`
   * **Your server's name:** `rpinto`
   * **Pick a username:** `rpinto-server`
4. **Configuració SSH:**
   * Casella **Install OpenSSH server** marcada.
5. **Paquets destacats:** No he sel·leccionat cap per mantenir la instal·lació neta.
### **Objetivo:** 
Configurar un servidor DNS para acceder a una página web mediante el dominio web.penafiel.lab.

Recomendación: Conectarte a MobaXterm para tener un control remoto y la ejecución de los comandos sean más flexibles

## 01. Instalación de paquetes

Podrás ejecutar los comandos de forma remota o directo en CentOS:

Instalación de BIND y herramientas para administrar y consultar el servicio DNS.

```bash
sudo dnf install bind bind-utils -y
```

---

## 02. Respaldo de la configuración

Antes de modificar el archivo original, se crea una copia de seguridad en el directorio previamente establecido.

```bash
sudo cp -a /etc/named.conf /root/backups_interciclo/named.conf.backup
sudo ls -l /root/backups_interciclo/
```

<details>
<summary>Verificación</summary>

Se comprueba la existencia del archivo `named.conf.backup` en el directorio de respaldos.

</details>

## 03. Configuración del servicio DNS

Abrir el archivo principal para establecer los parámetros de escucha, consultas y servidores externos.

```bash
sudo nano /etc/named.conf
```

**Parámetros configurados:**

```conf
listen-on port 53 { any; };
listen-on-v6 port 53 { none; };
allow-query { any; };
recursion yes;
allow-recursion { localhost; localnets; };

forwarders {
    1.1.1.1;
    8.8.8.8;
};
```

Muestra de como quedaría aplicando los cambios solicitados y manteniendo el resto de la configuración intacta:

```conf
options {
        listen-on port 53 { any; };
        listen-on-v6 port 53 { none; };
        directory       "/var/named";
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem_stats.txt";
        secroots-file   "/var/named/data/named.secroots";
        recursing-file  "/var/named/data/named.recursing";
        allow-query     { any; };

        /*
         - If you are building an AUTHORITATIVE DNS server, do NOT enable recursion.
         - If you are building a RECURSIVE (caching) DNS server, you need to enable
           recursion.
         - If your recursive DNS server has a public IP address, you MUST enable access
           control to limit queries to your legitimate users. Failing to do so will
           cause your server to become part of large scale DNS amplification
           attacks. Implementing BCP38 within your network would greatly
           reduce such attack surface
        */
        recursion yes;
        allow-recursion { localhost; localnets; };

        forwarders {
                1.1.1.1;
                8.8.8.8;
        };

        dnssec-validation yes;

        managed-keys-directory "/var/named/dynamic";
        geoip-directory "/usr/share/GeoIP";

        pid-file "/run/named/named.pid";
        session-keyfile "/run/named/session.key";

        /* https://fedoraproject.org/wiki/Changes/CryptoPolicy */
        include "/etc/crypto-policies/back-ends/bind.config";
};
```
Agregar la declaración de la zona DNS al final del archivo:

```conf
zone "penafiel.lab" IN {
    type master;
    file "penafiel.lab.zone";
    allow-update { none; };
};
```
Guarda cambios:` Ctrl + O, ENTER, CTRL + X`

## 04. Creación de la zona DNS

Crear el archivo que contendrá los registros del dominio.

```bash
sudo nano /var/named/penafiel.lab.zone
```

**Registros configurados:**

```conf
$TTL 86400
@ IN SOA ns1.penafiel.lab. admin.penafiel.lab. (
    2026112101
    3600
    1800
    604800
    86400
)
@       IN NS ns1.penafiel.lab.
@       IN A  192.168.0.235
ns1     IN A  192.168.0.235
web     IN A  192.168.0.235
```

## 05. Asignación de permisos y seguridad

Establecer el propietario, los permisos del archivo y su contexto de seguridad SELinux.

```bash
sudo chown root:named /var/named/penafiel.lab.zone
sudo chmod 640 /var/named/penafiel.lab.zone
sudo restorecon -v /var/named/penafiel.lab.zone
```

## 06. Validación y activación del servicio

**Comprobar los archivos de configuración:**

```bash
sudo named-checkconf
sudo named-checkzone penafiel.lab /var/named/penafiel.lab.zone
```

<details>
<summary>Resultado esperado</summary>

La zona debe finalizar con el mensaje `OK`, indicando que los registros son válidos.

</details>

**Iniciar y habilitar el servicio:**

```bash
sudo systemctl enable --now named
sudo systemctl status named
```

**Habilitar el tráfico DNS en el firewall:**

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
```

## 07. Prueba de resolución DNS

Realizar consultas para verificar que el dominio resuelva correctamente.

```bash
dig @127.0.0.1 web.penafiel.lab
nslookup web.penafiel.lab
```

**Resultado esperado:** `192.168.1.8`.

## 08. Configuración DNS en Windows

1. Presionar `Windows + R` y ejecutar `ncpa.cpl`.
2. Ingresar a las propiedades de la conexión activa.
3. Seleccionar **Protocolo de Internet versión 4 (TCP/IPv4)**.
4. Configurar los siguientes valores:

| Parámetro | Dirección |
|---|---|
| DNS preferido | `192.168.0.235` |
| DNS alternativo | Sin configurar |

Resultado de como debe quedar:

<img width="462" height="281" alt="image" src="https://github.com/user-attachments/assets/c21418f2-561c-4792-9879-7303ef427305" />

## 09. Comprobación desde Windows

Abrir el símbolo del sistema (CMD) y ejecutar:

```bash
nslookup web.penafiel.lab
```

**Resultado esperado:** Resolución del dominio hacia `192.168.1.8`.

<img width="425" height="162" alt="image" src="https://github.com/user-attachments/assets/e3f1f532-5c68-4a4a-96cd-39449b82f431" />


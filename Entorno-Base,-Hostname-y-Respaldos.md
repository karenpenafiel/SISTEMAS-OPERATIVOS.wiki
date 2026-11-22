
> **Objetivo:** Comprobar la identificación del sistema y verificar que el servidor cuenta con conectividad de red.

---

## 01. Identificación del sistema

Ejecutar los siguientes comandos para obtener información básica del servidor:

```bash
whoami
hostname
ip a
```
La ejecución de los comandos muestra la siguiente información:

- **Usuario:** `anika`
- **Nombre del equipo:** `nix-ka`
- **Dirección IP:** `192.168.0.235`

<img width="514" height="302" alt="image" src="https://github.com/user-attachments/assets/d45c9de7-598f-4547-8554-64220efd91d2" />

## 02. Prueba de conectividad

Comprobar la comunicación con una dirección externa mediante 10 paquetes:

```bash
ping -c 10 8.8.8.8
```

### Resultado a obtener:

* `10 packets transmitted, 10 received, 0% packet loss`
---
<img width="400" height="230" alt="image" src="https://github.com/user-attachments/assets/ca748f70-9827-4d8e-8e92-409821d1c688" />


## 03. Creación y verificación del directorio de respaldos

```bash
sudo mkdir -p /root/backups_interciclo/
```
- **Función:** Crea el directorio destinado a almacenar las copias de seguridad.
- **Permisos:** Requiere privilegios de administrador (`sudo`).

```bash
sudo ls -ld /root/backups_interciclo/
```
- **Función:** Muestra los detalles del directorio creado.
- **Verificación:**

<img width="412" height="85" alt="image" src="https://github.com/user-attachments/assets/2be4d26c-c1e2-4a70-9254-90aee571b5cd" />



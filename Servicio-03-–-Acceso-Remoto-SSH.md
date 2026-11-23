
# Configuración del Servicio SSH y Conexión mediante MobaXterm

## 01. Instalación y activación de SSH

Actualizar los paquetes e instalar el servidor OpenSSH.

```bash
sudo dnf update -y
sudo dnf install openssh-server -y
```

**Habilitar e iniciar el servicio:**

```bash
sudo systemctl enable --now sshd
sudo systemctl status sshd
```

**Resultado esperado:** El servicio `sshd` debe aparecer como `active (running)`.

---

## 02. Respaldo de la configuración SSH

Guardar una copia del archivo original en el directorio de respaldos previamente creado.

```bash
sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.backup
sudo ls -l /root/backups_interciclo/
```

**Verificación:** Se comprueba la existencia del archivo `sshd_config.backup`.

---

## 03. Modificación del puerto SSH

Abrir el archivo de configuración para cambiar el puerto predeterminado.

```bash
sudo nano /etc/ssh/sshd_config
```

Buscar la línea:

```conf
#Port 22
```

Modificarla por:

```conf
Port 2121
```

Guardar los cambios con `Ctrl + O`, `Enter` y salir con `Ctrl + X`.

---

## 04. Configuración de SELinux

Instalar la herramienta necesaria para administrar los puertos de SELinux.

```bash
sudo dnf install policycoreutils-python-utils -y
```

**Registrar el nuevo puerto SSH:**

```bash
sudo semanage port -a -t ssh_port_t -p tcp 2121
```
Si el puerto ya se encuentra registrado, utilizar:

```bash
sudo semanage port -m -t ssh_port_t -p tcp 2121
```

---

## 05. Configuración del firewall

Permitir el acceso SSH mediante el nuevo puerto y actualizar las reglas del firewall.

```bash
sudo firewall-cmd --permanent --add-port=2121/tcp
sudo firewall-cmd --reload
```

**Verificar los puertos permitidos:**

```bash
sudo firewall-cmd --list-ports
```

**Resultado esperado:** Debe aparecer `2121/tcp`.

---

## 06. Reinicio y comprobación del servicio

Aplicar los cambios realizados en la configuración SSH.

```bash
sudo systemctl restart sshd
sudo systemctl status sshd
```

**Comprobar el puerto de escucha:**

```bash
sudo ss -tlnp | grep ssh
```

**Resultado esperado:** El servicio SSH debe estar escuchando en el puerto `2121`.

---

## 07. Conexión remota mediante MobaXterm

Abrir MobaXterm y seleccionar **Session → SSH**.

Introducir los siguientes datos:

| Parámetro | Configuración |
|---|---|
| Remote host | IP del servidor CentOS `192.168.0.235` |
| Specify username | Usuario de CentOS `anika`|
| Port | `2121` |

Presionar **OK** para iniciar la conexión.

Ingresar la contraseña del usuario cuando sea solicitada.

**Resultado esperado:** Se establece una conexión SSH remota con el servidor CentOS mediante MobaXterm.

<img width="643" height="424" alt="Captura de pantalla 2026-11-22 231126" src="https://github.com/user-attachments/assets/84ff80dc-486c-4ca0-b7c6-0e07f33dc620" />

Conexión exitosa:

<img width="606" height="260" alt="image" src="https://github.com/user-attachments/assets/f2e6fdda-f081-4d0f-a421-eaa586926197" />

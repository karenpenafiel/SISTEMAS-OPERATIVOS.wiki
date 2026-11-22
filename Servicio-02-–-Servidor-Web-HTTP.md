
# Configuración del Servidor HTTP (Apache)

## 01. Instalación y verificación de Apache

Instalar el servicio HTTP y sus herramientas de administración.

```bash
sudo dnf install httpd -y
```

**Consultar la versión instalada:**

```bash
httpd -v
```

**Comprobar el estado del servicio:**

```bash
sudo systemctl status httpd
```

**Iniciar el servicio:**

```bash
sudo systemctl start httpd
sudo systemctl status httpd
```

---

## 02. Configuración del firewall

Verificar las reglas actuales y habilitar el tráfico HTTP.

```bash
sudo firewall-cmd --list-all
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

**Resultado esperado:** El servicio `http` aparece entre los servicios permitidos.

---

## 03. Respaldo y modificación de la página web

Antes de modificar el archivo original de Apache, guardar una copia en el directorio de respaldos previamente creado.

```bash
sudo cp -a /usr/share/httpd/noindex/index.html /root/backups_interciclo/index.html.backup
sudo ls -l /root/backups_interciclo/
```

**Verificación:** Se comprueba la existencia del archivo `index.html.backup` en el directorio de respaldos.

**Abrir el archivo para editarlo:**

```bash
sudo nano /usr/share/httpd/noindex/index.html
```

Modificar la línea `<h1></h1>` e incorporar el nombre:

```html
<h1>KAREN ARIANA PEÑAFIEL CAMACHO</h1>
```

Guardar los cambios con `Ctrl + O`, presionar `Enter` y salir con `Ctrl + X`.

---

## 04. Incorporación del logotipo institucional

1. Primero dentro de CentOS busca el logo UCUENCATEC y elimina su fondo, posteriormente descarga el logo y coloca en imágenes, no lo dejes en descargas.
2. Copiar el logotipo al directorio del servidor web y establecer sus permisos y contexto SELinux.

En MobaXterm ejecuta:

```bash
sudo cp ~/Imágenes/logo.jpeg /var/www/html/logo.jpg
sudo chown apache:apache /var/www/html/logo.jpg
sudo chmod 644 /var/www/html/logo.jpg
sudo restorecon -v /var/www/html/logo.jpg
```

**Resultado esperado:** El logotipo queda ubicado en `/var/www/html/` con el propietario y los permisos correspondientes.

---

## 05. Integración del logotipo en la página web

En la terminal de CentOS:

Abrir nuevamente el archivo HTML:

```bash
sudo nano /usr/share/httpd/noindex/index.html
```

En la barra superior (`<nav class="navbar ..."><div class="container">`), incorporar el logotipo institucional junto al logotipo de CentOS:

```html
<img src="logo.jpg" alt="Logo" style="height:55px; margin-left:15px; margin-right:auto; vertical-align:middle;">
```

Guardar los cambios con `Ctrl + O`, `Enter` y `Ctrl + X`.

---

## 06. Comprobación del servicio HTTP

Verificar que Apache se encuentre funcionando correctamente.

```bash
sudo systemctl status httpd
```

Abrir el navegador e ingresar la dirección del dominio configurado en el servidor DNS `penafiel.la

```text
http://web.penafiel.lab
```

**Resultado esperado:** Se visualiza la página web personalizada con el nombre y el logotipo institucional.

<img width="949" height="559" alt="Captura de pantalla 2026-11-22 113226" src="https://github.com/user-attachments/assets/e5a76a62-7c2c-494e-a032-4bf6708ad63f" />
b`:
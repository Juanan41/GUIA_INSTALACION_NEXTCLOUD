# 🚀 GUÍA DETALLADA DE INSTALACIÓN: Nextcloud en Nginx (Stack LEMP)

## 📌 1. Decisiones de Arquitectura del Proyecto

| Componente | Elección | Justificación |
| :--- | :--- | :--- |
| **SGD / Docman** | Nextcloud (versión estable) | Solución de código abierto para almacenamiento y colaboración. |
| **Sistema Operativo** | Ubuntu 22.04 LTS | Base robusta para VM, WSL2 o VPS. |
| **Servidor Web** | Nginx | Elegido por su rendimiento superior a Apache para servir archivos. |
| **Base de Datos** | MariaDB | Base de datos compatible con MySQL, ideal para entornos de código abierto. |
| **Dominio (DNS)** | `docman.su_dominio.es` | Reemplazar con el DNS real para la publicación. |

---

## 💻 2. Preparación del Servidor Base (Ubuntu 22.04)

### 2.1. Actualización del Sistema Base

```bash
# Sincronizar la lista de paquetes disponibles en los repositorios
sudo apt update 

# Actualizar todos los paquetes instalados a sus últimas versiones
sudo apt upgrade -y

### 2.2. Instalación del Servidor Web, DB y PHP

# Instalar Servidor Web Nginx
sudo apt install nginx -y 

# Instalar MariaDB (Base de Datos)
sudo apt install mariadb-server -y 

# Instalar PHP y los módulos CRUCIALES para que Nextcloud funcione correctamente.
# php-fpm: es el FastCGI Process Manager que permite a Nginx procesar PHP.
# php-mysql: Conector entre PHP y la base de datos MariaDB.
# php-apcu, php-imagick: Módulos de optimización de rendimiento y previsualización de imágenes.
sudo apt install php-fpm php-mysql php-cli php-gd php-curl php-intl php-mbstring php-xml php-zip php-apcu php-imagick -y

### 2.3. Configuración y Seguridad de MariaDB
Asegurar la instalación de MariaDB:

sudo mysql_secure_installation

--------------------------------------------------------------------
# COMENTARIO DETALLADO: Este comando guía para establecer la contraseña de root, eliminar usuarios anónimos y deshabilitar el login remoto de root.
--------------------------------------------------------------------
# Crear la Base de Datos y el Usuario para Nextcloud:

# Acceder a la consola de MariaDB
sudo mysql

# Crear la base de datos con codificación UTF8MB4 (Necesario para emojis y compatibilidad moderna)
CREATE DATABASE nextcloud_db CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

# Crear un usuario específico ('nextcloud_user') y su contraseña. ¡CAMBIAR POR UNA CONTRASEÑA SEGURA!
CREATE USER 'nextcloud_user'@'localhost' IDENTIFIED BY 'SU_CONTRASEÑA_SEGURA';

# Otorgar todos los permisos necesarios al usuario sobre la base de datos
GRANT ALL PRIVILEGES ON nextcloud_db.* TO 'nextcloud_user'@'localhost';

# Aplicar los cambios y salir
FLUSH PRIVILEGES;
EXIT;

--------------------------------------------------------------------
### COMENTARIO DETALLADO: El uso de 'localhost' restringe el acceso a la base de datos solo desde el propio servidor (más seguro).
--------------------------------------------------------------------

⚙️ 3. Instalación de Nextcloud y Permisos
3.1. Descarga del Código Fuente de Nextcloud

# Moverse al directorio temporal para la descarga
cd /tmp

# Descargar la última versión estable del servidor Nextcloud
wget https://download.nextcloud.com/server/releases/latest.zip

# Instalar unzip si no está disponible
sudo apt install unzip -y

# Descomprimir el archivo zip. Se creará una carpeta llamada 'nextcloud'
sudo unzip latest.zip

# Mover la carpeta de Nextcloud al directorio web estándar de Nginx
sudo mv nextcloud /var/www/

### 3.2. Configuración de Permisos (¡Paso CRÍTICO!)

# Asignar la propiedad de la carpeta 'nextcloud' al usuario 'www-data'. 
# Este es el usuario con el que se ejecutan Nginx y PHP-FPM. Sin esto, Nextcloud no puede escribir.
sudo chown -R www-data:www-data /var/www/nextcloud/

# Asignar permisos seguros para archivos (640) y directorios (750). 
# Esto restringe la escritura a solo el propietario y grupo (www-data).
sudo find /var/www/nextcloud/ -type d -exec chmod 750 {} \;
sudo find /var/www/nextcloud/ -type f -exec chmod 640 {} \;

------------------------------------------------------------------------
# COMENTARIO DETALLADO: Los permisos incorrectos (demasiado abiertos o demasiado cerrados) son la principal causa de fallos en Nextcloud (ej. "data directory is invalid").
------------------------------------------------------------------------

🌐 4. Configuración del Servidor Web Nginx
4.1. Crear el Bloque de Servidor (Virtual Host)

# Deshabilitar el archivo de configuración por defecto de Nginx (para evitar conflictos)
sudo rm /etc/nginx/sites-enabled/default

# Crear y abrir el archivo de configuración para Nextcloud
sudo nano /etc/nginx/sites-available/nextcloud.conf

### Contenido del archivo nextcloud.conf: (Copiar y pegar, reemplazando docman.su_dominio.es)

upstream php-handler {
    # Usamos el socket UNIX por defecto para una comunicación más rápida y segura entre Nginx y PHP-FPM
    server unix:/run/php/php-fpm.sock;
}

server {
    listen 80;
    server_name docman.su_dominio.es; 
    
    # Directorio raíz donde están los archivos de Nextcloud
    root /var/www/nextcloud;

    # Ocultar directorios críticos de configuración y datos al acceso público
    location ~ ^/(?:build|tests|config|lib|3rdparty|templates|data)/ {
        deny all;
    }
    location ~ ^/(?:updater|ocdata)/ {
        deny all;
    }

    # Configuración principal
    index index.php index.html /index.php;

    location / {
        # Regla para manejar las URLs bonitas de Nextcloud
        try_files $uri $uri/ /index.php$is_args$args;
    }

    # Bloque para procesar scripts PHP
    location ~ \.php(?:$|/) {
        # Parámetros necesarios para FastCGI
        fastcgi_split_path_info ^(.+?\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        fastcgi_pass php-handler;
        fastcgi_intercept_errors on;

        # Mejorar el manejo de buffers
        fastcgi_buffer_size 16k;
        fastcgi_buffers 4 16k;
    }

    # Optimización para servir archivos estáticos (CSS, JS, fuentes) con caché
    location ~* \.(?:css|js|woff|woff2|ttf|svg|eot)$ {
        expires 6M;
        access_log off;
    }
}

-----------------------------------------------------------------------
# COMENTARIO DETALLADO: Este Virtual Host está optimizado para Nextcloud. El try_files y la configuración fastcgi_pass son el corazón de la interacción Nginx-PHP.
-----------------------------------------------------------------------

4.2. Habilitación y Reinicio de Servicios

# Crear el enlace simbólico para activar la configuración en Nginx
sudo ln -s /etc/nginx/sites-available/nextcloud.conf /etc/nginx/sites-enabled/

# Verificar la sintaxis de la configuración de Nginx antes de reiniciar (¡IMPRESCINDIBLE!)
sudo nginx -t

# Reiniciar los servicios para aplicar los cambios
sudo systemctl restart nginx
# Reiniciar el gestor de procesos PHP
sudo systemctl restart php8.x-fpm

----------------------------------------------------------------------
# COMENTARIO DETALLADO: El comando nginx -t previene errores de sintaxis que podrían dejar el servidor web inoperativo.
# ✅ 5. Finalización de la Instalación por Navegador
# Acceso: Abra su navegador y acceda a: http://docman.su_dominio.es (o la IP/dominio que haya configurado).

# Interfaz Web: Se iniciará el asistente de configuración de Nextcloud.

# Crear Cuenta Admin: Defina el usuario y contraseña del administrador.

# Configuración de la Base de Datos: Rellene con los datos creados en el Paso 2.3:

# Usuario: nextcloud_user

# Contraseña: SU_CONTRASEÑA_SEGURA

# Base de datos: nextcloud_db

# Servidor: localhost

# Haga clic en "Finalizar la instalación".

# COMENTARIO FINAL: La instalación está completa. Recuerde que en un entorno de producción (como el VPS del Quevedo), debería implementar un certificado SSL (Let's Encrypt) para usar HTTPS y asegurar el tráfico.
-----------------------------------------------------------------------
El comentario final: "La instalación está completa. Recuerde que en un entorno de producción (como el VPS del Quevedo), debería implementar un certificado SSL (Let's Encrypt) para usar HTTPS y asegurar el tráfico." se refiere a la seguridad y cifrado de datos.

1. Entorno de Producción (VPS del Quevedo)
Entorno de Producción: Se refiere a un servidor real y público donde los datos son reales y accesibles por usuarios externos, a diferencia de un entorno de prueba (como su VirtualBox o Docker local).

VPS (Servidor Privado Virtual): Es la máquina donde su aplicación estará disponible en Internet. Cuando migren del entorno de prueba local al VPS del Quevedo, su Nextcloud será público.

2. HTTPS vs. HTTP
HTTP (HyperText Transfer Protocol): Es el protocolo que usa su navegador para comunicarse con el servidor web. El problema es que toda la información (incluyendo contraseñas y documentos) se envía en texto plano, sin cifrar. Si alguien intercepta la comunicación, puede leer todo fácilmente.

HTTPS (HTTP Secure): Es el mismo protocolo, pero con una capa extra de seguridad (SSL/TLS). Esto significa que toda la información enviada entre su navegador y el servidor está cifrada (encriptada). Si alguien la intercepta, solo verá datos sin sentido. *

3. Certificado SSL (Secure Sockets Layer)
Propósito: Un certificado SSL es un archivo digital instalado en el servidor que prueba la identidad del sitio web y habilita la conexión cifrada (HTTPS).

¿Qué hace?: Permite el "apretón de manos" inicial entre el servidor y el navegador, creando un túnel seguro. Cuando ve el candado verde 🟢 en la barra de direcciones, significa que la conexión es segura gracias a un certificado SSL.

4. Let's Encrypt
¿Qué es?: Es una autoridad de certificación gratuita, automatizada y abierta que proporciona certificados SSL.

Ventaja: Hace que implementar HTTPS sea gratis y accesible para todos. Para su VPS, usar Let's Encrypt con una herramienta como Certbot es el método estándar para obtener y renovar el certificado automáticamente.

📝 Resumen del Significado
El comentario le indica que, tan pronto como su Nextcloud esté en el VPS del Quevedo, debe pasar de usar una URL como http://docman.su_dominio.es a https://docman.su_dominio.es para proteger los documentos y las credenciales de sus usuarios del robo o la interceptación.
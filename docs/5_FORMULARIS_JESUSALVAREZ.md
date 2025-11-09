**(IAW)**

**FORMULARIS**

**JESÚS ÁLVAREZ OLMO 2 ASIX**

**Objetivo:**

- Gestión de Sesiones HTTP: Comprender las diferencias entre los métodos de envío de datos (POST vs. GET).
- Validación y Control: Aprender a validar formularios y manejar errores en la entrada de datos.
- Manipulación de archivos: gestión y procesamiento de archivos subidos al servidor.
- Interacción Dinámica: Crear una experiencia de usuario interactiva para mostrar los datos y los mensajes personalizados segundos la entrada.

  **0.- Creación de una carpeta para la práctica.**

  Las webs las guardaré en el directorio /var/www/html al ser la raiz web de ngnix:

**cd /var/www/html**

**sudo mkdir practica5**

Doy permisos: 

**sudo chown -R $USER:$USER practica5 sudo chmod -R 755 /var/www/html/practica5/ cd practica5**

Cambio de propietario para que no solo acceda root:

**sudo chown -R www-data:www-data /var/www/html/practica5/**

**1.- Creación formularioA (POST):**

**sudo nano formularioA.html**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.001.jpeg)

**sudo nano procesarA.php**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.002.jpeg)

**2.- Creación formularioA (GET):**

**sudo nano formularioA-get.html**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.003.jpeg)


**3.- Creación procesarA-get.php**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.004.jpeg)

**4.- Creación formulario B (Subir archivo)**

**sudo nano formularioB.html**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.005.jpeg)

**sudo nano procesarB.php**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.006.jpeg)

PERMISOS a los archivos html creados:

**sudo chmod 755 /var/www/html/practica5/formularioA.html sudo chmod 755 /var/www/html/practica5/formularioA-get.html**

**5.- Creación de la carpeta para archivos**

**sudo mkdir uploads**

**sudo chmod 755 /var/www/html/practica5/uploads/**


**6.- Configurar NGINX para procesar PHP**

**sudo nano /etc/nginx/sites-available/default**

server {

`    `listen 80;

`    `server\_name \_;

`    `root /var/www/html;

`    `index index.html index.htm index.php;

\# Configuración para PHP

`    `location ~ \.php$ {

`        `include snippets/fastcgi-php.conf;

`        `fastcgi\_pass unix:/var/run/php/php8.3-fpm.sock;     }

`    `location ~ /\.ht {         deny all;

`    `}

}

**sudo nano /etc/nginx/sites-enable/default**
**\
` `(configuración para que en el socket se ejecuten PHP)

**ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default**

(redirigir enlace simbolico a sites-avaliable)

**server {**

`    `**listen 80;**

`    `**server\_name \_;**

`    `**root /var/www/html;**

`    `**index index.html index.htm index.php;**

`    `**location / {**

`        `**try\_files $uri $uri/ =404;     }**

`    `**location ~ \.php$ {**

`        `**include snippets/fastcgi-php.conf;**

`        `**fastcgi\_pass unix:/var/run/php/php8.3-fpm.sock;     }**

`    `**location ~ /\.ht {         deny all;**

`    `**}**

**}**

**Reiniciar servicios:**

**sudo systemctl restart nginx**

**sudo systemctl restart php8.3-fpm**

**NOTA:** Para acceder a los formularios siempre con http://

**http://192.168.18.34/practica5/formularioA.html http://192.168.18.34/practica5/formularioB.html**

**FormularioA.html (CON POST los datos quedan protedidos):**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.007.jpeg)

**Al php donde se ha enviado los resultados del formulario rellenado**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.008.jpeg)

**FormularioA.html (CON GET los datos no quedan protedidos):**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.009.jpeg)

**FormularioB.html (selecciono archivo jesusalvarez.txt)**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.010.png)

**Cuando le doy a subir archivo cambia al .php y almacena en el directorio de almacenaje en el server.**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.011.jpeg)

**Directorio de almacenaje de los .txt «uploads»**

![](Aspose.Words.6fb7365b-62bd-4f45-a5e4-1bc8bffd0aaf.012.png)

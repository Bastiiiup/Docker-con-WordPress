
version: "3.9"
 Versión del formato de Docker Compose (puede omitirse, pero indica compatibilidad).


  db:
Nombre del servicio: la base de datos se llama db.

    image: mariadb:11
Usa la imagen oficial de MariaDB versión 11.

    environment:
Variables de entorno para configurar la base de datos.

      - MYSQL_ROOT_PASSWORD=wp_root_123
Contraseña del usuario root (administrador de la base de datos).

      - MYSQL_DATABASE=wp_db
Crea una base de datos llamada wp_db al iniciar.

      - MYSQL_USER=wp_user
      - MYSQL_PASSWORD=wp_pass_123
Crea un usuario normal (wp_user) con esa contraseña y permisos sobre la base de datos.

    volumes:
      - wp_db:/var/lib/mysql
Guarda los datos de la base de datos en un volumen llamado wp_db, para que no se pierdan si el contenedor se borra.

    restart: unless-stopped
Si se apaga por error se reinicia automáticamente


  wordpress:
Nombre del servicio que corre el sitio WordPress.

    image: wordpress:6-apache
Usa la imagen oficial de WordPress versión 6, con el servidor Apache.

    ports:
      - "8082:80"
Abre el puerto 8082 del computador y lo conecta al puerto 80 del contenedor (para entrar desde el navegador con localhost:8082).

    environment:
Variables de entorno que conectan WordPress con la base de datos.

      - WORDPRESS_DB_HOST=db
Indica que la base de datos está en el servicio db.

      - WORDPRESS_DB_NAME=wp_db
      - WORDPRESS_DB_USER=wp_user
      - WORDPRESS_DB_PASSWORD=wp_pass_123
Son los mismos datos configurados en la base de datos (nombre, usuario y contraseña).

    volumes:
      - wp_html:/var/www/html
Guarda los archivos del sitio (temas, plugins, etc.) en el volumen wp_html.

    depends_on:
      - db
Hace que el contenedor de WordPress espere a que la base de datos esté lista antes de iniciarse.

    restart: unless-stopped
Igual que antes: se reinicia solo si se apaga, a menos que lo detengas tú.


volumes:
  wp_db:
  wp_html:
Define los volúmenes persistentes para guardar datos y archivos aunque borres los contenedores.
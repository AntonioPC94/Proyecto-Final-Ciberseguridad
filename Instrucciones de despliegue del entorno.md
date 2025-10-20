# Instrucciones de despliegue del entorno

## Índice

1. [Introducción](#introducción)
2. [Recursos utilizados](#recursos-utilizados)
3. [Topología de red](#topología-de-red)
4. [Script de despliegue de la topología](#script-de-despliegue-de-la-topología)
5. [Playbooks](#playbooks)

## Introducción

En esta parte del proyecto, diseñaremos una topología de red en GNS3 que simule la estructura de una organización real, incorporando vulnerabilidades específicas en cada host desplegado para simular un ataque sobre ellos. Nos apoyaremos en GNS3Fy para construir la estructura de red mediante un script, asegurando un proceso eficiente y consistente. Finalmente, desplegaremos configuraciones vulnerables sobre los dispositivos de manera automática a través de Ansible.

## Recursos utilizados

Para poder desplegar la topología, requeriremos de los siguientes recursos:

- Python v3.12.1
- Pydantic v1.9.2 (Librería de Python)
- Windows Powershell
- GNS3 v2.2.43
- GNS3Fy v0.8.0 (Librería de Python)

## Topología de red

Como indicamos anteriormente, para realizar el despliegue de la topología, elaboraremos un script en Python utilizando GNS3Fy y Pydantic, asegurando así un despliegue exitoso en nuestro servidor de GNS3.

La topología que queremos desplegar se compone de los siguientes dispositivos:

- Nube Cloud.
- Router/Firewall PFSense v2.7.0.
- Ethernet Switch.
- Ubuntu Desktop Guest 22.04. (Servidor Ansible)
- Ubuntu Desktop Guest 22.04. (Cliente)
- Windows 10 Enterprise Evaluation (Cliente)

Los dispositivos se encuentran alojados en un servidor de GNS3 en forma de plantillas. Por lo tanto, nuestro script, que detallaremos más adelante, se encargará de utilizar estas plantillas para crear e interconectar los dispositivos dentro de un proyecto de GNS3.

Una vez desplegada la topología, debería de quedar de la siguiente manera:

![EscenarioPFinal](img/EscenarioPFinal.png)

## Script de despliegue de la topología

A continuación, vamos a revisar y explicar por bloques el código empleado en el script que nos ha permitido desplegar la topología de red:

- El primer bloque importa las clases necesarias de la biblioteca `gns3fy` y establece las variables básicas para la conexión y la gestión del proyecto en GNS3. Esto incluye la URL del servidor, las credenciales de autenticación y el nombre del proyecto que se va a manejar.

```

from gns3fy import Gns3Connector, Project, Node, Link

server_url = "http://192.168.1.74:80"
username = 'grupo4'
password = 'Manz4n$V%rDe'
project_name = "ProyectoFinalCECiberseguridadG4"

```

- El segundo bloque crea una instancia de `Gns3Connector`, que es el objeto a través del cual se interactúa con el servidor GNS3. Los parámetros incluyen la dirección del servidor y las credenciales de usuario, lo que permite autenticar las solicitudes hacia el servidor.

```

# Creando el conector con autenticación
server = Gns3Connector(server_url, user=username, cred=password)

```

- El tercer bloque recupera todos los proyectos existentes en el servidor GNS3 y revisa si alguno coincide con el nombre del proyecto que se desea crear. Si encuentra un proyecto existente con el mismo nombre, lo elimina para evitar duplicados y asegurar que el entorno está limpio para una nueva configuración.

```

# Verificar si el proyecto ya existe y eliminarlo si es así
existing_projects = server.get_projects()
for proj in existing_projects:
    if proj['name'] == project_name:  # Corregido para acceder al nombre usando la clave del diccionario
        project = Project(project_id=proj['project_id'], connector=server)
        project.delete()
        print(f"Proyecto existente '{project_name}' eliminado.")

```

- El cuarto bloque crea un nuevo proyecto en GNS3 utilizando el nombre y el conector especificados. Esto configura un nuevo espacio en el servidor GNS3 donde se pueden añadir nodos y configurar la red virtual según sea necesario.

```

# Crear un nuevo proyecto
project = Project(name=project_name, connector=server)
project.create()
print(f"Nuevo proyecto '{project_name}' creado.")

```

- El quinto bloque lista todas las plantillas que van a ser desplegadas posteriormente en el sexto bloque a través de una función.

```

# Lista de plantillas a desplegar y sus nombres
nodes_to_deploy = [
    {"template_id": "39e257dc-8412-3174-b6b3-0ee3ed6a43e9", "name": "Nube_Cloud"},
    {"template_id": "abd8c506-2f57-4b1a-b0cf-447cbbec79ee", "name": "R1_PFSense"},
    {"template_id": "1966b864-93e7-32d5-965f-001384eec461", "name": "Switch"},
    {"template_id": "3f8652a2-2260-432a-8702-759db0c13c51", "name": "PC1"},
    {"template_id": "3f8652a2-2260-432a-8702-759db0c13c51", "name": "PC2"},
    {"template_id": "b84f5c78-5611-488f-8173-16dfefe83349", "name": "PC3"}
]

```

**Nota: Para conocer la ID de todas las plantillas del servidor de GNS3, utilizamos otro script que adjuntaremos a este proyecto.**

- El sexto bloque declara una función que recorre la lista mostrada en el bloque anterior, donde cada nodo se crea basado en una plantilla específica y se registra en el proyecto GNS3. Si ocurre un error durante el despliegue, se captura y se imprime un mensaje de error.

```
# Desplegando nodos y almacenando sus node_id
deployed_nodes = {}

def deploy_nodes():
    for node_info in nodes_to_deploy:
        node = Node(project_id=project.project_id, connector=server, name=node_info["name"], template_id=node_info["template_id"])
        node.create()
        deployed_nodes[node.name] = node.node_id  # Almacenar node_id por nombre
        print(f"Nodo '{node.name}' creado con éxito en el proyecto '{project.name}' usando la plantilla ID {node_info['template_id']}")

try:
    deploy_nodes()
except Exception as e:
    print(f"Error al desplegar nodos: {e}")

```

- El séptimo y último bloque se centra en la creación de enlaces entre los nodos desplegados en el proyecto. Para ello, se debe especificar el ID de cada uno, números de adaptador y puerto. Cualquier error durante la creacióna de dichos enlaces, se captura y se muestra por pantalla.

```
# Conectar Nube_Cloud con R1_PFSense
try:
    link1 = Link(project_id=project.project_id, connector=server, nodes=[
        {"node_id": deployed_nodes["Nube_Cloud"], "adapter_number": 0, "port_number": 0},
        {"node_id": deployed_nodes["R1_PFSense"], "adapter_number": 0, "port_number": 0}
    ])
    link1.create()
    print("Enlace creado entre Nube_Cloud y R1_PFSense.")
except Exception as e:
    print(f"Error al crear el enlace entre Nube_Cloud y R1_PFSense: {e}")

# Conectar R1_PFSense con Switch
try:
    link2 = Link(project_id=project.project_id, connector=server, nodes=[
        {"node_id": deployed_nodes["R1_PFSense"], "adapter_number": 1, "port_number": 0},
        {"node_id": deployed_nodes["Switch"], "adapter_number": 0, "port_number": 0}
    ])
    link2.create()
    print("Enlace creado entre R1_PFSense y Switch.")
except Exception as e:
    print(f"Error al crear el enlace entre R1_PFSense y Switch: {e}")

try:
# Conectar Switch (Ethernet1) con PC1
    link_pc1 = Link(project_id=project.project_id, connector=server, nodes=[
        {"node_id": deployed_nodes["Switch"], "adapter_number": 0, "port_number": 1},
        {"node_id": deployed_nodes["PC1"], "adapter_number": 0, "port_number": 0}
    ])
    link_pc1.create()
    print("Enlace creado entre Switch (Ethernet1) y PC1.")

# Conectar Switch (Ethernet2) con PC2
    link_pc2 = Link(project_id=project.project_id, connector=server, nodes=[
        {"node_id": deployed_nodes["Switch"], "adapter_number": 0, "port_number": 2},
        {"node_id": deployed_nodes["PC2"], "adapter_number": 0, "port_number": 0}
    ])
    link_pc2.create()
    print("Enlace creado entre Switch (Ethernet2) y PC2.")

# Conectar Switch (Ethernet3) con PC3
    link_pc3 = Link(project_id=project.project_id, connector=server, nodes=[
        {"node_id": deployed_nodes["Switch"], "adapter_number": 0, "port_number": 3},
        {"node_id": deployed_nodes["PC3"], "adapter_number": 0, "port_number": 0}
    ])
    link_pc3.create()
    print("Enlace creado entre Switch (Ethernet3) y PC3.")

except Exception as e:
    print(f"Error al crear los enlaces entre el Switch y los PCs: {e}")
```

# Playbooks

Después de desplegar el entorno, lo configuraremos utilizando playbooks de Ansible. Estas configuraciones incluirán servicios y programas vulnerables que se explotarán más adelante.

## Playbook 1: Moodle vulnerable

En este primer playbook, desplegaremos distintos servicios con el fin de levantar una plataforma Moodle vulnerable. Dicho playbook se compone de las siguientes partes de código:

### 1. Definición del objetivo del playbook y ejecución de tareas con permisos elevados

- La etiqueta `hosts` hará que el playbook se ejecute en el servidor especificado bajo el grupo `moodleserver`.

- La etiqueta `become` hará que las tareas descritas a continuación se ejecuten con privilegios elevados.

```
- hosts: moodleserver
  become: yes
```

### 2. Definición de variables

Las siguientes variables definen la versión de Moodle a instalar, los parámetros de la base de datos y las rutas para la instalación de Moodle.

```
vars:
  ansible_python_interpreter: /usr/bin/python3
  moodle_version: "3.4.1"
  db_name: "moodle"
  db_user: "moodle_g4"
  db_password: "grupo4rules"
  db_root_password: "grupo4rules"
  moodle_www_root: "/var/www/html"
  moodle_data_root: "/var/moodledata"
```

### 3. Tasks

#### 3.1. Añadir el repositorio de PHP 7.1

```
- name: Añadir el repositorio de PHP 7.1
  apt_repository:
    repo: ppa:ondrej/php
    state: present
```

Se añade un repositorio de terceros que contiene varias versiones de PHP.

#### 3.2. Actualizar e instalar paquetes necesarios

```
- name: Actualizar e instalar paquetes necesarios
  apt:
    update_cache: yes
    name:
      - apache2
      - mysql-server
      - php7.1
      - libapache2-mod-php7.1
      - php7.1-mysql
      - php7.1-xml
      - php7.1-curl
      - php7.1-zip
      - php7.1-gd
      - php7.1-intl
      - php7.1-xmlrpc
      - php7.1-soap
      - php7.1-mbstring
      - php7.1-ldap
      - php7.1-bcmath
      - php7.1-opcache
      - unzip
      - python3-pip
    state: present
```

Actualiza la caché del paquete y luego instala Apache, MySQL y varias extensiones de PHP necesarias para Moodle.

#### 3.3. Instalar pip para Python 3

```
- name: Instalar pip para Python 3
  apt:
    name: python3-pip
    state: present
```

Asegura que `pip` para Python 3 está instalado.

#### 3.4. Instalar módulo PyMySQL

```
- name: Instalar módulo PyMySQL
  pip:
    name: PyMySQL
    state: present
    executable: pip3
```

Instala el módulo `PyMySQL` usando `pip3`, necesario para que Ansible pueda gestionar MySQL.

#### 3.5. Iniciar y habilitar Apache

```
- name: Iniciar y habilitar Apache
  systemd:
    name: apache2
    state: started
    enabled: yes
```

Inicia el servicio Apache y asegura que se habilite para arrancar al iniciar el sistema.

#### 3.6. Configurar contraseña root de MySQL

```
- name: Configurar contraseña root de MySQL
  mysql_user:
    name: root
    host: localhost
    password: "{{ db_root_password }}"
    login_user: root
    login_password: "{{ db_root_password }}"
    login_unix_socket: /var/run/mysqld/mysqld.sock
    state: present
```

Configura la contraseña para el usuario `root` de MySQL, sirviéndose de las variables mencionadas al principio del playbook.

#### 3.7. Crear base de datos para Moodle

```
- name: Crear base de datos para Moodle
  mysql_db:
    name: "{{ db_name }}"
    state: present
    login_user: root
    login_password: "{{ db_root_password }}"
    login_unix_socket: /var/run/mysqld/mysqld.sock
```

Crea una base de datos llamada `moodle`, sirviéndose de las variables mencionadas al principio del playbook.

#### 3.8. Crear usuario de base de datos para Moodle

```
- name: Crear usuario de base de datos para Moodle
  mysql_user:
    name: "{{ db_user }}"
    password: "{{ db_password }}"
    priv: "{{ db_name }}.*:ALL"
    state: present
    login_user: root
    login_password: "{{ db_root_password }}"
    login_unix_socket: /var/run/mysqld/mysqld.sock
```

Crea un usuario de MySQL (`moodle_g4`) con privilegios sobre la base de datos `moodle`.

#### 3.9. Descargar Moodle

```
- name: Descargar Moodle
  get_url:
    url: "https://github.com/moodle/moodle/archive/refs/tags/v3.4.1.zip"
    dest: "/tmp/moodle-{{ moodle_version }}.zip"
```

Descarga el archivo zip de Moodle de la versión especificada desde GitHub.

#### 3.10. Extraer Moodle

```
- name: Extraer Moodle
  unarchive:
    src: "/tmp/moodle-{{ moodle_version }}.zip"
    dest: "{{ moodle_www_root }}"
    remote_src: yes
```

Extrae el contenido del archivo zip en el directorio web de Apache (`/var/www/html`).

#### 3.11. Establecer permisos en el directorio de Moodle

```
- name: Establecer permisos en el directorio de Moodle
  file:
    path: "{{ moodle_www_root }}"
    owner: www-data
    group: www-data
    recurse: yes
```

Establece los permisos del directorio de Moodle para que el usuario y grupo `www-data` (usado por Apache) tengan control sobre él.

#### 3.12. Crear directorio de datos de Moodle

```
- name: Crear directorio de datos de Moodle
  file:
    path: "{{ moodle_data_root }}"
    state: directory
    owner: www-data
    group: www-data
    mode: '0770'
```

Crea el directorio para los datos de Moodle (`/var/moodledata`) con los permisos adecuados.

#### 3.13. Configurar Apache para Moodle

```
- name: Configurar Apache para Moodle
  copy:
    content: |
      <VirtualHost *:80>
          ServerAdmin webmaster@localhost
          DocumentRoot {{ moodle_www_root }}
          <Directory {{ moodle_www_root }}>
              Options FollowSymLinks
              AllowOverride All
              Require all granted
          </Directory>
          ErrorLog ${APACHE_LOG_DIR}/error.log
          CustomLog ${APACHE_LOG_DIR}/access.log combined
      </VirtualHost>
    dest: /etc/apache2/sites-available/moodle.conf
```

Copia una configuración de Apache para Moodle en el directorio de sitios disponibles.

#### 3.14. Deshabilitar el sitio por defecto de Apache

```
- name: Deshabilitar el sitio por defecto de Apache
  command: a2dissite 000-default.conf
```

Deshabilita el sitio por defecto de Apache para evitar conflictos.

#### 3.15. Habilitar sitio Moodle en Apache

```
- name: Habilitar sitio Moodle en Apache
  command: a2ensite moodle.conf
```

Habilita la nueva configuración de sitio de Moodle en Apache.

#### 3.16. Habilitar módulo rewrite de Apache

```
- name: Habilitar módulo rewrite de Apache
  command: a2enmod rewrite
```

Habilita el módulo `rewrite` de Apache, necesario para las URLs amigables en Moodle.

#### 3.17. Reiniciar Apache para aplicar cambios

```
- name: Reiniciar Apache para aplicar cambios
  systemd:
    name: apache2
    state: restarted
```

Reinicia Apache para que los cambios en la configuración surtan efecto.

#### 3.18. Ajustar configuración de PHP para Moodle

```
- name: Ajustar configuración de PHP para Moodle
  lineinfile:
    path: /etc/php/7.1/apache2/php.ini
    regexp: "{{ item.regexp }}"
    line: "{{ item.line }}"
  with_items:
    - { regexp: '^post_max_size', line: 'post_max_size = 50M' }
    - { regexp: '^upload_max_filesize', line: 'upload_max_filesize = 50M' }
    - { regexp: '^max_execution_time', line: 'max_execution_time = 300' }
    - { regexp: '^max_input_time', line: 'max
```

#### 3.19. Reiniciar Apache para aplicar cambios de PHP

```
- name: Reiniciar Apache para aplicar cambios de PHP
  systemd:
    name: apache2
    state: restarted
```

Reinicia Apache para aplicar cambios de configuración de PHP.

#### 3.20. Configurar Moodle

```
- name: Configurar Moodle
  template:
    src: moodle-config.php
    dest: "{{ moodle_www_root }}/config.php"
    owner: www-data
    group: www-data
    mode: '0644'
```

Copia el archivo de configuración de Moodle al directorio adecuado.

### 4. Handlers

```
handlers:
  - name: reiniciar apache
    systemd:
      name: apache2
      state: restarted
```

Define un handler que reinicia Apache cuando es necesario.

### 5. moodle-config.php

```
<?php  // Moodle configuration file

unset($CFG);
global $CFG;
$CFG = new stdClass();

$CFG->dbtype    = 'mysqli';
$CFG->dblibrary = 'native';
$CFG->dbhost    = 'localhost';
$CFG->dbname    = 'moodle';
$CFG->dbuser    = 'moodle_g4';
$CFG->dbpass    = 'grupo4rules';
$CFG->prefix    = 'mdl_';
$CFG->dboptions = array (
  'dbpersist' => false,
  'dbport' => '',
  'dbsocket' => '',
  'dbcollation' => 'utf8mb4_unicode_ci',
);

$CFG->wwwroot   = 'http://localhost/moodle';
$CFG->dataroot  = '/var/moodledata';
$CFG->admin     = 'admin';

$CFG->directorypermissions = 0777;

require_once(__DIR__ . '/lib/setup.php');
```

Este archivo de configuración es esencial para el funcionamiento de Moodle, ya que define cómo Moodle se conecta a la base de datos y establece varias configuraciones importantes.

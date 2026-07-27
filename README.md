# AllEliteGames

Sistema web de gestión para una tienda de videojuegos. Permite administrar el
catálogo de productos, los clientes, el personal, las ventas y la operación
diaria de la tienda a través de un panel privado accesible mediante inicio de
sesión.

La aplicación está construida como un proyecto web Java EE siguiendo el patrón
Modelo–Vista–Controlador (MVC), con vistas en JSP, un servlet controlador
central y una capa de acceso a datos (DAO) sobre MySQL.

## Características

El sistema ofrece operaciones CRUD (crear, listar, editar, actualizar y
eliminar) sobre los siguientes módulos:

- Clientes
- Empleados
- Tiendas
- Géneros
- Videojuegos
- Consolas
- Proveedores
- Suscripciones
- Membresías
- Ventas
- Métodos de pago
- Devoluciones

Además incluye:

- Autenticación de empleados mediante usuario y contraseña.
- Validación de formularios en el lado del servidor (campos obligatorios,
  longitud máxima, formato de fechas y expresiones regulares en módulos como
  Suscripciones).
- Navegación mediante un panel principal con menús desplegables organizados por
  área, cargando cada módulo dentro de un `iframe`.

## Arquitectura

El proyecto sigue una arquitectura MVC clásica sobre servlets y JSP:

- **Vista (`web/*.jsp`)**: páginas JSP que renderizan la interfaz con Bootstrap.
  El menú de navegación vive en `principal.jsp` y cada entidad tiene su propia
  página (`Cliente.jsp`, `Empleado.jsp`, `Videojuego.jsp`, etc.).
- **Controlador (`controlador/`)**:
  - `Controlador.java`: front controller (servlet mapeado en `/Controlador`).
    Recibe los parámetros `menu` y `accion` por `GET`/`POST` y despacha la
    petición al DAO correspondiente, devolviendo el control a la vista mediante
    `RequestDispatcher`.
  - `Validar.java`: servlet de inicio de sesión (mapeado en `/Validar`). Valida
    las credenciales del empleado y, si son correctas, reenvía a
    `Controlador?menu=Principal`.
- **Modelo (`modelo/`)**: para cada entidad existe una clase POJO (por ejemplo
  `Cliente`) y su clase DAO asociada (por ejemplo `ClienteDAO`) que encapsula el
  acceso a datos mediante JDBC y `PreparedStatement`.
- **Configuración (`config/Conexion.java`)**: fábrica de conexiones JDBC hacia
  la base de datos MySQL.

El flujo de una petición típica es:

```
Navegador -> Controlador (menu, accion) -> DAO -> MySQL
                       |
                       v
                  JSP (vista)
```

## Estructura del proyecto

```
GestorTiendaVideojuegos/
├── AllEliteGames/                  Proyecto web (NetBeans + Ant)
│   ├── build.xml                   Script de build de Ant
│   ├── nbproject/                  Configuración del proyecto NetBeans
│   ├── src/java/
│   │   ├── config/
│   │   │   └── Conexion.java       Conexión JDBC a MySQL
│   │   ├── controlador/
│   │   │   ├── Controlador.java    Front controller (CRUD de todos los módulos)
│   │   │   └── Validar.java        Servlet de autenticación
│   │   └── modelo/                 POJOs y DAOs por entidad
│   │       ├── Cliente.java / ClienteDAO.java
│   │       ├── Empleado.java / EmpleadoDAO.java
│   │       ├── Videojuego.java / VideojuegoDAO.java
│   │       └── ...
│   └── web/
│       ├── index.jsp               Pantalla de inicio de sesión
│       ├── principal.jsp           Panel principal con menú de navegación
│       ├── inicio.jsp              Página de bienvenida (dentro del iframe)
│       ├── *.jsp                   Vistas CRUD de cada módulo
│       ├── resources/              Hojas de estilo (general.css, inicio.css, style.css)
│       ├── img/                    Imágenes e iconografía
│       └── WEB-INF/
│           ├── web.xml             Declaración de servlets y mapeos
│           └── glassfish-web.xml   Configuración del servidor GlassFish
└── DBAllEliteGames.sql             Script de creación y carga de la base de datos
```

> El directorio `AllEliteGames/build/` contiene artefactos generados por la
> compilación y no forma parte del código fuente.

## Tecnologías

- **Lenguaje**: Java 8 (`source`/`target` 1.8).
- **Plataforma**: Java EE Web — Servlet 4.0, JSP y JSTL.
- **Base de datos**: MySQL, mediante MySQL Connector/J 5.1.47 (driver
  `com.mysql.jdbc.Driver`).
- **Servidor de aplicaciones**: GlassFish 5 (perfil `gfv5ee8`).
- **Build**: Apache Ant, con la estructura estándar de proyecto web de NetBeans.
- **Frontend**: Bootstrap 4.5.3, Font Awesome 6.4.0 y jQuery (cargados desde
  CDN).

## Modelo de datos

La base de datos `DBAllEliteGames` está definida en `DBAllEliteGames.sql` e
incluye las siguientes tablas y relaciones principales:

| Tabla         | Descripción                        | Relaciones (claves foráneas)                          |
| ------------- | ---------------------------------- | ----------------------------------------------------- |
| `Clientes`    | Datos de los clientes              | —                                                     |
| `Empleado`    | Personal de la tienda y sus accesos| —                                                     |
| `Generos`     | Géneros de videojuegos             | —                                                     |
| `Proveedores` | Proveedores de productos           | —                                                     |
| `Tiendas`     | Sucursales                         | `codigoEmpleado` -> `Empleado`                        |
| `Videojuegos` | Catálogo de videojuegos            | `codigoGenero` -> `Generos`, `codigoProveedor` -> `Proveedores` |
| `Consolas`    | Catálogo de consolas               | `codigoProveedor` -> `Proveedores`                    |
| `Suscripciones` | Suscripciones de clientes        | `codigoCliente` -> `Clientes`, `codigoVideojuego` -> `Videojuegos` |
| `Membresias`  | Membresías de clientes             | `codigoCliente` -> `Clientes`                         |
| `MetodosPago` | Métodos de pago disponibles        | —                                                     |
| `Ventas`      | Registro de ventas                 | `codigoCliente` -> `Clientes`, `codigoEmpleado` -> `Empleado`, `codigoMetodoPago` -> `MetodosPago` |
| `Devoluciones`| Devoluciones asociadas a ventas    | `codigoVenta` -> `Ventas`                             |

El script incluye datos de ejemplo para todas las tablas y un procedimiento
almacenado (`sp_AgregarEmpleado`) utilizado para cargar los empleados iniciales.

## Requisitos previos

- JDK 8.
- MySQL Server (compatible con el conector 5.1.47).
- GlassFish 5.
- Apache Ant (o NetBeans, que lo integra).
- MySQL Connector/J 5.1.47. La ruta del `.jar` está referenciada en
  `AllEliteGames/nbproject/project.properties` y debe ajustarse a la ubicación
  local del conector.

## Puesta en marcha

### 1. Crear la base de datos

Ejecute el script SQL en su servidor MySQL. El script elimina la base de datos
si ya existe, la vuelve a crear y carga los datos de ejemplo:

```bash
mysql -u root -p < DBAllEliteGames.sql
```

### 2. Configurar la conexión

La conexión está definida en `AllEliteGames/src/java/config/Conexion.java`:

```java
conexion = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/DBAllEliteGames?useSSL=false",
    "quintom", "admin");
```

Ajuste el host, el puerto, el usuario y la contraseña según su entorno. El
archivo incluye además una línea de conexión alternativa comentada como
referencia.

### 3. Compilar y desplegar

Desde el directorio `AllEliteGames/`, compile y genere el archivo `.war` con
Ant:

```bash
ant dist
```

Esto produce `dist/AllEliteGames.war`, que puede desplegarse en GlassFish 5.
Alternativamente, abra el proyecto en NetBeans y utilice la opción de ejecutar
sobre el servidor GlassFish configurado.

### 4. Acceder al sistema

Abra la aplicación en el navegador (por ejemplo,
`http://localhost:8080/AllEliteGames/`). Se mostrará la pantalla de inicio de
sesión (`index.jsp`).

Las credenciales corresponden a los empleados cargados por el script SQL. Todos
los usuarios de ejemplo comparten la contraseña `123`. Algunos usuarios
disponibles:

| Usuario       | Contraseña |
| ------------- | ---------- |
| `jgonzalez`   | `123`      |
| `aecheverria` | `123`      |
| `parmas123`   | `123`      |

Tras autenticarse correctamente se accede al panel principal (`principal.jsp`),
desde donde se navega por todos los módulos.

## Consideraciones

Este proyecto fue desarrollado por el equipo AllEliteGames como parte de un
proyecto escolar de la Fundación Kinal, por lo que tiene un carácter académico y
de aprendizaje. Antes de utilizarlo en un entorno real conviene tener en cuenta:

- Las credenciales de la base de datos están escritas directamente en el código
  fuente (`Conexion.java`); se recomienda externalizarlas.
- Las contraseñas de los empleados se almacenan en texto plano en la base de
  datos.
- Algunas consultas de búsqueda y eliminación concatenan parámetros
  directamente en la sentencia SQL; se recomienda usar `PreparedStatement` con
  parámetros en todos los casos.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulte el archivo
[LICENSE](LICENSE) para más detalles.

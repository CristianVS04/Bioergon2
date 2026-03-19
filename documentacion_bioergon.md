# 📋 Documentación del Proyecto — Plataforma BioErgon

> **Versión:** 1.0 | **Fecha:** Marzo 2026 | **Confidencial — Uso interno y del cliente**

---

## 1. ¿Qué es la Plataforma BioErgon?

La **Plataforma BioErgon** es una aplicación web diseñada para **crear, gestionar y analizar cuestionarios ergonómicos** de forma centralizada. Permite a los profesionales de la ergonomía y la salud laboral recopilar datos de los trabajadores mediante formularios personalizados, y después visualizar los resultados de forma gráfica e intuitiva.

En pocas palabras: es una herramienta que **digitaliza el proceso de evaluación ergonómica**, desde la creación del cuestionario hasta el análisis de las respuestas.

---

## 2. ¿Para qué sirve?

| Funcionalidad | Descripción |
|---|---|
| 📝 **Crear formularios** | Los administradores diseñan cuestionarios con distintos tipos de preguntas desde un editor visual |
| 👥 **Gestión de usuarios** | Sistema de registro, inicio de sesión y perfiles con dos niveles de acceso |
| ✅ **Responder cuestionarios** | Los usuarios rellenan los formularios que tienen asignados |
| 📊 **Análisis de resultados** | Panel de estadísticas con gráficos interactivos por formulario |
| 📥 **Exportar datos** | Descarga de respuestas en formato CSV o envío por correo |
| 🗂️ **Historial de versiones** | Guardado automático de las versiones anteriores de cada formulario |
| 🛠️ **Mantenimiento del sistema** | Limpieza de archivos huérfanos (formularios, respuestas e imágenes sin registros asociados) |

---

## 3. Funcionalidades Detalladas

### 3.1 Editor de Formularios (Form Builder)

El editor permite diseñar cuestionarios complejos desde el navegador sin necesidad de programar. Cuenta con una **interfaz de 3 columnas**:
- 🔲 **Panel izquierdo:** Paleta con los tipos de preguntas disponibles.
- 📄 **Centro:** Vista previa del formulario en tiempo real.
- ⚙️ **Panel derecho:** Propiedades de la pregunta seleccionada (texto, opciones, si es obligatoria, imagen adjunta, etc.).

**Tipos de preguntas disponibles:**

| Tipo | Descripción |
|---|---|
| Texto corto | Respuesta en una sola línea |
| Texto largo | Respuesta de varias líneas (comentarios, observaciones) |
| Opción múltiple | El usuario elige una sola opción entre varias |
| Casillas (checkbox) | El usuario puede marcar varias opciones a la vez |
| Lista desplegable | Menú de selección |
| Calificación (estrellas) | Puntuación del 1 al 5 |
| Fecha | Selector de fecha |
| **Mapa Muscular (Espalda)** | Imagen interactiva del cuerpo trasero para señalar zonas de dolor o tensión |
| **Mapa de Mano** | Imagen interactiva de la mano para indicar zonas afectadas |

> 💡 Los **Mapas Corporales Interactivos** son una funcionalidad exclusiva que permite recoger datos anatómicos de forma intuitiva y visual, sin necesidad de describir con texto qué zona del cuerpo está afectada.

**Otras opciones del editor:**
- Reordenar preguntas (mover arriba/abajo).
- Marcar preguntas como **obligatorias**.
- Adjuntar **imágenes** a cualquier pregunta.
- Configurar **lógica condicional**: mostrar u ocultar preguntas en función de respuestas anteriores.
- Previsualizar el formulario antes de publicarlo.
- Los formularios pueden configurarse como **visibles u ocultos** para los usuarios.

---

### 3.2 Sistema de Usuarios y Roles

La aplicación distingue dos tipos de usuarios:

**👤 Usuario estándar**
- Puede ver y responder los formularios que estén publicados.
- Solo tiene acceso a sus propias respuestas.
- Puede editar su perfil (nombre, apellidos, correo, avatar, contraseña).

**🔑 Administrador**
- Acceso completo: crear, editar, clonar y eliminar formularios.
- Puede ver las respuestas de **todos** los usuarios.
- Gestiona la visibilidad de los formularios.
- Accede al panel de estadísticas y al módulo de mantenimiento.
- Puede gestionar las cuentas de usuario.

**Métodos de acceso:**
- Registro manual con usuario y contraseña.
- Inicio de sesión con **cuenta de Google** (OAuth 2.0).

---

### 3.3 Responder Formularios

Cuando un usuario accede a un formulario publicado:
1. Se abre en una vista limpia y optimizada para el respondedor.
2. Se validan en tiempo real los campos marcados como obligatorios.
3. Al enviar, la respuesta queda guardada en la base de datos y en un archivo JSON.

---

### 3.4 Panel de Estadísticas

Accesible desde cualquier formulario (solo administradores), muestra un análisis automático de todas las respuestas recibidas.

- **Filtro por rango de fechas** para segmentar la información.
- Los gráficos se adaptan al tipo de pregunta:
  - **Doughnut** (dona) para preguntas de opción múltiple y desplegables.
  - **Barras horizontales** para casillas de verificación y mapas corporales.
  - **Radar** para preguntas de calificación (muestra distribución de votos y media).
  - **Lista de respuestas** para preguntas de texto libre.
- Cada gráfico utiliza una **paleta de colores diferente** para mayor diferenciación visual.

---

### 3.5 Exportación y Notificaciones

- **CSV:** Descarga de todas las respuestas de un formulario en formato de hoja de cálculo compatible con Excel.
- **Gmail:** Envío automático de un resumen de respuestas por correo electrónico (requiere configuración de cuenta Gmail).

---

### 3.6 Mantenimiento del Sistema

La página de mantenimiento (solo administradores) detecta y permite eliminar archivos huérfanos que pueden acumularse con el uso:
- Archivos JSON de formularios sin registro en la BD.
- Archivos JSON de respuestas sin registro asociado.
- Avatares de usuarios eliminados.
- Imágenes de preguntas de formularios ya borrados.

---

## 4. Cómo se Usa: Guía Paso a Paso

### Para el Administrador

```
1. Accede en el navegador a: http://[dirección-del-servidor]:5000
2. Inicia sesión con tus credenciales de administrador.
3. En "Formularios", pulsa "+ Nuevo Formulario" y escribe el nombre.
4. Haz clic en "Editar" para abrir el Form Builder:
   - Arrastra o haz clic en tipos de preguntas para añadirlas.
   - Configura cada pregunta en el panel derecho.
5. Guarda el formulario. Puedes previsualizar antes de publicar.
6. Activa la visibilidad con el botón de ojo 👁 para que los usuarios puedan verlo.
7. Cuando tengas respuestas, ve a "Estadísticas" del formulario para ver los gráficos.
8. Exporta los datos con "Descargar CSV" cuando necesites analizarlos en Excel.
```

### Para el Usuario

```
1. Accede a la plataforma con tu usuario/correo y contraseña (o Google).
2. Verás la lista de formularios disponibles.
3. Pulsa "Responder" en el formulario correspondiente.
4. Rellena todas las preguntas (las marcadas con * son obligatorias) y envía.
5. En "Mis Respuestas" puedes revisar el historial de tus respuestas anteriores.
```

---

## 5. Dependencias del Proyecto

Para poder trabajar con el código fuente o desplegar la aplicación, se necesitan los siguientes programas y librerías.

### 5.1 Requisitos del Sistema

| Requisito | Versión mínima | Obligatorio | Uso |
|---|---|---|---|
| **Python** | 3.10+ (recomendado 3.13) | ✅ Sí | Servidor backend |
| **Node.js** | 18+ | ✅ Sí | Compilación del frontend React |
| **npm** | Incluido con Node.js | ✅ Sí | Gestor de paquetes de frontend |
| **XAMPP** | 8.x+ | ⚙️ Solo si se usa MySQL | Proporciona el servidor MySQL/MariaDB para entornos de producción o equipos con múltiples usuarios |

### 5.2 Dependencias Python (Backend)

Se instalan automáticamente con `pip install -r requirements.txt`:

| Paquete | Versión mínima | Función |
|---|---|---|
| `Flask` | ≥ 2.3 | Framework web principal |
| `Flask-SQLAlchemy` | ≥ 3.0 | Integración del ORM con Flask |
| `Flask-WTF` | ≥ 1.2 | Protección CSRF en formularios |
| `SQLAlchemy` | ≥ 2.0 | ORM (mapeo base de datos) |
| `PyMySQL` | ≥ 1.1 | Conector para MySQL (opcional) |
| `passlib` + `pbkdf2` | ≥ 1.7 | Hash seguro de contraseñas |
| `werkzeug` | ≥ 2.3 | Utilidades de seguridad HTTP |
| `Authlib` | ≥ 1.3 | Autenticación con Google OAuth |
| `requests` | ≥ 2.31 | Peticiones HTTP externas |
| `python-dotenv` | ≥ 1.0 | Carga de variables de entorno |
| `gunicorn` | ≥ 21.2 | Servidor WSGI para producción |

### 5.3 Dependencias Node.js / Frontend

Se instalan automáticamente con `npm install` dentro de la carpeta [form_builder/](file:///f:/cuestionarios_Bioergon/bioergon-anty/app.py#1316-1326):

| Paquete | Versión | Función |
|---|---|---|
| `react` | 19.x | Librería de interfaz de usuario |
| `react-dom` | 19.x | Renderizado de React en el navegador |
| `react-scripts` | 5.x | Herramientas de compilación (Create React App) |
| `chart.js` | Incluido | Motor de gráficos |
| `react-chartjs-2` | Incluido | Componente React para Chart.js |

---

## 6. Instalación y Arranque

### Paso 1: Descargar el proyecto

```bash
# Opción A: clonar desde Git
git clone [URL-del-repositorio]
cd bioergon-anty

# Opción B: descomprimir el archivo .zip proporcionado
```

### Paso 2: Configurar las variables de entorno

Copia el archivo [.env.example](file:///f:/cuestionarios_Bioergon/bioergon-anty/.env.example) y renómbralo como [.env](file:///f:/cuestionarios_Bioergon/bioergon-anty/.env). Luego edita sus valores:

```env
# Clave secreta de Flask (cadena aleatoria larga, cámbiala)
FLASK_SECRET_KEY=pon_aqui_una_clave_secreta_larga_y_aleatoria

# Contraseña del primer usuario administrador
DEFAULT_ADMIN_PASSWORD=contraseña_segura_del_admin

# Google OAuth (opcional, si quieres "Continuar con Google")
GOOGLE_CLIENT_ID=tu_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=tu_client_secret

# Gmail (opcional, para envío de resúmenes por correo)
GMAIL_USER=tu_correo@gmail.com
GMAIL_APP_PASSWORD=tu_contraseña_de_aplicacion_gmail
```

> ⚠️ **El archivo [.env](file:///f:/cuestionarios_Bioergon/bioergon-anty/.env) nunca debe subirse a GitHub** — ya está excluido en el [.gitignore](file:///f:/cuestionarios_Bioergon/bioergon-anty/.gitignore) del proyecto.

### Paso 3: Instalar dependencias Python

```bash
pip install -r requirements.txt
```

### Paso 4: Compilar el Frontend (React)

```bash
cd form_builder
npm install
npm run build
cd ..
```

> Este paso genera la carpeta `form_builder/build/` que Flask sirve automáticamente. Solo es necesario repetirlo si se modifica el código React.

### Paso 5: Arrancar el servidor

```bash
python app.py
```

El servidor estará disponible en: **`http://127.0.0.1:5000`**

Al arrancar por primera vez, la aplicación crea automáticamente:
- La base de datos `forms.db` con la estructura necesaria.
- Un usuario administrador con el nombre `admin` y la contraseña definida en `.env`.

> 💡 Si necesitas cambiar la contraseña del administrador después de crearlo, puedes hacerlo desde la página de **Perfil** dentro de la propia aplicación, sin necesidad de tocar la base de datos directamente.

---

## 7. Base de Datos

La aplicación soporta dos modos de base de datos:

### Opción A — SQLite (por defecto, sin instalación adicional)

Por defecto, la aplicación crea automáticamente un archivo `forms.db` en la raíz del proyecto. **No es necesario instalar ningún servidor de base de datos.** Esta opción es ideal para desarrollo local y despliegues de pequeña escala.

### Opción B — MySQL con XAMPP (para producción o equipos con múltiples usuarios)

Si se necesita un servidor de base de datos más robusto (recomendado para uso en producción o cuando varios usuarios trabajan a la vez), se puede usar **MySQL** a través de **XAMPP**.

**Pasos para configurar MySQL con XAMPP:**

1. Descarga e instala **XAMPP** desde [https://www.apachefriends.org](https://www.apachefriends.org).
2. Abre el **Panel de Control de XAMPP** y arranca el módulo **MySQL** (y opcionalmente Apache).
3. Accede a **phpMyAdmin** (`http://localhost/phpmyadmin`) y crea una base de datos nueva (por ejemplo: `bioergon_db`).
4. Añade las siguientes variables al archivo `.env` del proyecto:

```env
DB_USER=root
DB_PASSWORD=          # dejar vacío si XAMPP usa root sin contraseña
DB_HOST=localhost
DB_NAME=bioergon_db
```

5. Al arrancar la aplicación (`python app.py`), creará automáticamente las tablas necesarias en esa base de datos.

> ⚠️ Si las variables `DB_USER` y `DB_NAME` **no están definidas** en `.env`, la aplicación usará SQLite automáticamente. XAMPP solo es necesario si se quiere trabajar con MySQL.

### Estructura de almacenamiento

```
bioergon-anty/
├── forms.db              → Base de datos principal (usuarios, formularios, respuestas)
├── formularios/          → Archivos JSON con la estructura de cada formulario
│   └── versiones/        → Historial automático de versiones anteriores
├── respuestas/           → Archivos JSON con las respuestas individuales
└── static/uploads/       → Imágenes subidas (avatares y fotos de preguntas)
```

---

## 8. Seguridad

- Las contraseñas se almacenan cifradas con el algoritmo **PBKDF2-SHA256** (no se guardan en texto plano).
- Todos los formularios incluyen protección **CSRF** para prevenir envíos maliciosos desde terceros.
- La autenticación con Google sigue el estándar **OAuth 2.0 + OpenID Connect**.
- En producción es obligatorio definir `FLASK_SECRET_KEY` en el `.env`.

---

## 9. Resolución de Problemas Frecuentes

| Problema | Solución |
|---|---|
| El servidor no arranca | Verifica que Python ≥ 3.10 esté instalado y que se ejecutó `pip install -r requirements.txt` |
| El editor de formularios no carga | Asegúrate de haber ejecutado `npm install && npm run build` dentro de `form_builder/` |
| Error de conexión a MySQL | Comprueba que XAMPP esté abierto y el módulo MySQL esté en estado **Running** (verde) |
| MySQL: "Access denied" | Revisa que el `DB_USER`, `DB_PASSWORD` y `DB_NAME` en `.env` coincidan con los de phpMyAdmin |
| "Continuar con Google" falla | Verifica que `GOOGLE_CLIENT_ID` y `GOOGLE_CLIENT_SECRET` estén correctamente configurados en `.env` |
| No llegan correos por Gmail | Usa una "contraseña de aplicación" generada desde la cuenta de Google, no la contraseña normal |
| La página de mantenimiento muestra archivos huérfanos | Son archivos sin registro en BD; puedes eliminarlos de forma segura desde la misma página |

---

*© 2026 BioErgon — Todos los derechos reservados.*

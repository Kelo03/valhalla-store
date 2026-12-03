# Valhalla Store

Tienda online de videojuegos hecha con Django. Fue un proyecto grupal de una materia de 2° año de Ingeniería Informática (Facultad de Ingeniería, Universidad Nacional de Jujuy, 2022). El grupo se llamaba "teamLaEscuela", y de ahí viene el nombre de las carpetas del proyecto.

## Funcionalidades

- **Usuarios:** registro, inicio y cierre de sesión.
- **Catálogo de juegos:** listado con búsqueda por nombre o desarrolladora, filtro por categoría y página de detalle de cada juego.
- **Administración del catálogo:** alta, edición y baja de juegos, con imágenes. Solo pueden hacerlo los usuarios administradores.
- **Carrito de compras:** agregar juegos, sumar y restar unidades, quitar y vaciar el carrito. El total se calcula en todas las páginas.
- **Comprobante** de compra.
- **Formulario de contacto** que envía un email al negocio y una confirmación al cliente.
- Páginas de **preguntas frecuentes** y **acerca de**, con carruseles y efectos en JavaScript.

## Tecnologías

Python · Django 4.2 · SQLite · HTML, CSS y JavaScript · Bootstrap · Pillow (imágenes) · django-ckeditor

## Cómo correrlo en local

**Requisitos:** Python 3.10 o superior.

1. Clonar el repositorio y crear un entorno virtual:

   ```bash
   git clone https://github.com/Kelo03/valhalla-store.git
   cd valhalla-store
   python -m venv venv
   # Windows: venv\Scripts\activate
   # Mac/Linux: source venv/bin/activate
   pip install -r requirements.txt
   ```

2. Copiar `.env.example` como `.env` (en la raíz del repositorio) y poner una clave secreta. La cuenta de email es opcional: sin ella, los mails del formulario de contacto se muestran en la consola.

3. Crear la base de datos, cargar los juegos de ejemplo y crear un administrador:

   ```bash
   cd teamLaEscuela
   python manage.py migrate
   python manage.py loaddata juegos
   python manage.py createsuperuser
   ```

4. Levantar el servidor y entrar a `http://localhost:8000`:

   ```bash
   python manage.py runserver
   ```

Para probar la tienda como cliente, registrate con un usuario nuevo desde la pantalla de inicio. Para crear, editar o borrar juegos, entrá con el administrador.

Los 13 juegos de ejemplo tienen precios ficticios y se usan solo para mostrar la tienda.

## Mi participación

Proyecto grupal de 3 personas. Mi parte fue el diseño de la interfaz (compartido con el equipo), el inicio de sesión y registro de usuarios, y la administración del catálogo: alta, edición, baja y detalle de juegos. El resto de las funcionalidades las desarrollaron otros integrantes del equipo.

El proyecto se desarrolló originalmente en GitLab y se pasó a GitHub al terminar, por eso el historial empieza con el proyecto completo.

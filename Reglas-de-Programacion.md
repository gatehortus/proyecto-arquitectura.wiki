# Reglas de Programación — VeriPay

Estas son las reglas esenciales que todo integrante del equipo debe seguir al contribuir código al proyecto. Si un push no cumple con estas reglas, será revertido por el arquitecto y se remitirá al desarrollador a esta documentación.

---

## Reglas para Modelos (`models.py`)

1. **Cada modelo debe definir `__str__()`** para que sea legible en el admin y en logs.
2. **Usar `choices` para campos con valores finitos** (estados, tipos). No usar strings arbitrarios.
3. **Definir `related_name` en toda ForeignKey.** Esto permite acceso inverso explícito (ej. `proveedor.facturas.all()`).
4. **No escribir lógica de negocio en los modelos.** Los modelos solo representan datos y relaciones. La lógica va en `services.py`.
5. **Usar `on_delete` apropiado:** `CASCADE` para relaciones fuertes, `SET_NULL` con `null=True` para relaciones opcionales, `PROTECT` para prevenir borrado accidental.
6. **Cada modelo debe tener `class Meta`** con al menos `verbose_name`, `verbose_name_plural` y `ordering`.
7. **Incluir campos de auditoría:** `created_at = DateTimeField(auto_now_add=True)` y `updated_at = DateTimeField(auto_now=True)` cuando sea relevante.

## Reglas para Vistas / Controladores (`views.py`)

1. **Usar Class-Based Views (CBVs)** siempre que sea posible. Las vistas basadas en funciones solo se permiten para casos muy simples.
2. **Toda vista debe tener `LoginRequiredMixin`** como primera clase padre (excepto login y páginas públicas).
3. **Las vistas de escritura (crear, editar, eliminar) deben validar permisos** con `UserPassesTestMixin` verificando `is_staff`.
4. **No colocar lógica de negocio en las vistas.** Las vistas coordinan: reciben la petición, llaman al servicio, y devuelven la respuesta.
5. **Definir `success_url` o `get_success_url()`** en toda vista de escritura.
6. **Cada vista debe especificar `template_name`** explícitamente.

## Reglas para Servicios (`services.py`)

1. **La lógica de negocio va en `services.py`**, no en modelos ni en vistas.
2. **Las funciones de servicio deben ser puras cuando sea posible:** recibir datos, procesarlos, retornar resultado.
3. **Manejar excepciones de forma explícita.** No usar `except Exception` genérico.
4. **Documentar funciones complejas** con un comentario breve explicando qué hace y qué retorna.

## Reglas para Rutas (`urls.py`)

1. **Toda ruta debe estar asociada a una View.** No usar funciones lambda ni funciones sueltas en `urls.py`.
2. **Cada app debe tener su propio `urls.py`** e incluirse en el `urls.py` principal con `include()`.
3. **Definir `app_name`** en cada `urls.py` de app para namespacing.
4. **Usar `name` en todas las rutas** para referencia con `{% url %}` en templates.
5. **Las rutas deben ser descriptivas:** usar sustantivos para recursos (ej. `/proveedores/`, `/facturas/`) y verbos para acciones (ej. `/conciliacion/ejecutar/`).

## Reglas para Templates (`templates/`)

1. **Todo template de página debe extender `base.html`** (excepto `login.html` que es standalone).
2. **Todos los templates deben ser archivos `.html`**, nunca `.txt` ni otros formatos.
3. **Usar `{% block content %}` para el contenido** de cada página.
4. **Usar `{% include %}` para componentes reutilizables** (`_sidebar.html`, `_navbar.html`, `_messages.html`, `_pagination.html`).
5. **Los parciales llevan prefijo underscore:** `_sidebar.html`, `_navbar.html`.
6. **No escribir CSS inline en los templates.** Todo el CSS va en `static/css/`.
7. **No escribir JavaScript inline.** Todo el JS va en `static/js/`.
8. **Usar template tags de Django** para formateo (filtros, tags personalizados) en vez de lógica manual.

## Reglas para Formularios (`forms.py`)

1. **Usar Django ModelForm** para formularios asociados a un modelo.
2. **Definir explícitamente `fields`** en `Meta`. Nunca usar `fields = '__all__'`.
3. **Aplicar clases CSS de Bootstrap** en los `widgets` del formulario.
4. **Validaciones personalizadas** van en métodos `clean_<campo>()` o `clean()` del form.

## Reglas para Archivos Estáticos (`static/`)

1. **Organizar por tipo:** `static/css/`, `static/js/`, `static/img/`.
2. **Usar `{% static %}` en los templates** para referenciar archivos. Nunca usar rutas absolutas.
3. **Ejecutar `collectstatic`** antes de desplegar.

## Reglas para Docker

1. **No subir archivos `.env`** al repositorio. Usar variables de entorno en `docker-compose.yml`.
2. **El `entrypoint.sh` debe ejecutar migraciones automáticamente** al iniciar el contenedor.
3. **Usar `healthcheck`** en servicios de base de datos para asegurar que estén listos antes de conectar.

## Reglas para Git

1. **No hacer push directo a `master`** sin haber probado localmente.
2. **Los mensajes de commit deben ser descriptivos** y en español: `Agregar módulo de conciliación`, `Corregir validación de facturas`.
3. **No subir archivos generados:** `__pycache__/`, `db.sqlite3`, `*.pyc`, `node_modules/`.
4. **El archivo `.gitignore` debe mantenerse actualizado.**

## Reglas Generales

1. **Principio DRY (Don't Repeat Yourself):** si un bloque de código se repite, extraerlo a una función o template tag.
2. **Principio ETC (Easy To Change):** el código debe ser fácil de modificar. Preferir componentes desacoplados.
3. **Cada archivo debe tener comentario de autoría** en la primera línea.
4. **Internacionalización:** todos los textos visibles al usuario deben estar en `resources/lang/` para facilitar la traducción.

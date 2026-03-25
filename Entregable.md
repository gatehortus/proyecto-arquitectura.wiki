# Entregable #1 — Arquitectura MVC

## 1. Descripción del Proyecto

VERIPAY es un sistema web de conciliación automática de pagos desarrollado sobre el framework Django, orientado a departamentos de contabilidad y tesorería de medianas empresas que gestionan un volumen significativo de facturas con múltiples proveedores. El sistema centraliza y automatiza el proceso de verificación entre las facturas emitidas por los proveedores, los registros de pago provenientes de archivos bancarios y los certificados bancarios de pago, eliminando la necesidad de cruzar esta información de forma manual en hojas de cálculo.

El núcleo del sistema utiliza procesamiento OCR para extraer automáticamente los datos de las facturas cargadas en formato PDF o imagen, y un algoritmo de mapeo con porcentaje de confianza configurable para determinar si cada factura fue pagada de forma completa, parcial, duplicada o si no tiene registro de pago asociado.

## 2. Alcance del Proyecto

El sistema contempla los siguientes módulos funcionales:

### Gestión de proveedores y facturas
Registro de proveedores, carga de facturas en formato digital, extracción automática de datos mediante OCR y validación de integridad de la información extraída.

### Gestión de pagos
Carga de archivos de layout bancario en formato XLSX o CSV, registro de certificados bancarios individuales y almacenamiento estructurado de cada registro de pago.

### Conciliación
Ejecución del proceso de comparación entre facturas, registros de pago y certificados bancarios, con tolerancia configurable para discrepancias de monto. El sistema clasifica cada factura con uno de los siguientes estados: **EXACTA**, **PARCIAL**, **INCONSISTENTE** o **NO_ENCONTRADA**.

### Reportes
Generación de resúmenes del proceso de conciliación con estadísticas por proveedor y envío de notificaciones por correo electrónico con el reporte adjunto.

### Exclusiones
El proyecto no contempla en esta versión integración directa con APIs bancarias externas, soporte para múltiples monedas ni procesamiento de facturas manuscritas o en idiomas distintos al español.

## 3. Actores Involucrados

| Actor | Descripción |
|-------|-------------|
| **Usuario Administrador** | Responsable de registrar proveedores, cargar facturas y archivos de pagos, ejecutar el proceso de conciliación y consultar los reportes generados. Es el actor principal del sistema. |
| **Usuario Final / Revisor** | Consulta los resultados de la conciliación y los reportes sin capacidad de modificar datos. Corresponde a roles de auditoría interna o supervisión contable. |
| **Proveedores** | Actores externos que no interactúan directamente con el sistema, pero son el sujeto central del proceso ya que sus facturas y pagos son el objeto de la conciliación. |
| **Sistema OCR** | Componente interno que actúa de forma automática al momento de cargar una factura, extrayendo los campos relevantes sin intervención del usuario. |

## 4. Beneficio de la Propuesta

El proceso manual de conciliación de pagos es una de las tareas más repetitivas y propensas a error en la gestión contable de una empresa. Cruzar decenas o cientos de facturas contra extractos bancarios y certificados de pago consume horas de trabajo humano por ciclo y genera inconsistencias difíciles de rastrear.

VERIPAY reduce ese tiempo al automatizar la extracción de datos de facturas y el cruce con los registros bancarios, dejando al equipo contable únicamente las revisiones que requieren criterio humano. El resultado es un proceso más rápido, trazable y auditable, con un historial completo de cada conciliación ejecutada, los estados asignados a cada factura y los niveles de confianza de cada coincidencia encontrada.

## 5. Diagramas

### Diagrama de Clases

![Diagrama de Clases](diagrama_clases.png)

El diagrama muestra las entidades principales del sistema:
- **Proveedor** — Datos del proveedor (nombre, NIT, email, teléfono)
- **Factura** — Información de facturas con estados (PENDIENTE, PROCESADA, VALIDADA, PAGADA, PARCIAL, RECHAZADA, NO_ENCONTRADA)
- **ArchivoPagos** — Archivos bancarios cargados (CSV/XLSX)
- **RegistroPago** — Registros individuales de pago extraídos de los archivos
- **CertificadoBancario** — Certificados bancarios asociados a pagos
- **Coincidencia** — Resultado de la conciliación con tipo y porcentaje de confianza
- **ProcesoReconciliacion** — Proceso de conciliación ejecutado con tolerancia y estadísticas

### Diagrama de Flujo

![Diagrama de Flujo](diagrama_flujo.png)

El flujo principal del sistema:
1. Usuario inicia sesión como administrador
2. Registra proveedor en el sistema
3. Carga factura (PDF/JPG/PNG)
4. Sistema extrae datos via OCR y guarda la factura
5. Usuario carga archivo de pagos (CSV/XLSX)
6. Sistema registra los pagos del archivo
7. Usuario registra certificado bancario
8. Usuario ejecuta la conciliación
9. Sistema compara facturas vs pagos vs certificados
10. Clasifica cada factura: PAGADA, PARCIAL, INCONSISTENTE o NO_ENCONTRADA
11. Sistema guarda resultado y genera resumen
12. Usuario consulta resultados y reportes

### Diagrama de Arquitectura (MVT - Django)

![Diagrama de Arquitectura](diagrama_arquitectura.png)

La arquitectura sigue el patrón **MVT (Model-View-Template)** de Django:

- **CLIENTE** — Navegador web (Usuario Administrador / Usuario Final)
- **URL Dispatcher** (`urls.py`) — Enruta las peticiones HTTP a las vistas correspondientes
- **VISTA** (`views.py`) — Gestión de Facturas, Gestión de Pagos, Conciliación, Reportes, Autenticación
- **PLANTILLA** (`templates/`) — Templates HTML (login, dashboard, facturas, pagos, conciliación, reportes)
- **Lógica de Negocio** (`services.py`) — Extracción de datos, mapeo de coincidencias, validación, generación de reportes, correo
- **MODELO** (`models.py`) — Factura, Proveedor, ArchivoPagos, RegistroPago, CertificadoBancario, Coincidencia, ProcesoReconciliacion
- **CAPA DE DATOS** — PostgreSQL + Almacenamiento de medios (facturas, archivos de pagos, certificados, reportes)

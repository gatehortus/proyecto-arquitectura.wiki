# Funcionalidades Interesantes — VeriPay

Estas son las 4 funcionalidades interesantes del sistema, diferentes a las operaciones CRUD tradicionales (crear, editar, borrar, leer).

---

## 1. Procesamiento OCR de Facturas

**Descripción:** El sistema permite cargar una imagen de factura (JPG, PNG) o PDF y extrae automáticamente los datos relevantes utilizando Tesseract OCR: número de factura, monto total y fecha de emisión. La imagen se preprocesa (escala de grises, mejora de contraste, enfoque) para maximizar la precisión del reconocimiento. El resultado muestra los datos extraídos con un porcentaje de confianza.

**Archivos de implementación:**

| Archivo | Línea | Descripción |
|---------|-------|-------------|
| `facturas/services.py` | Línea 12 | `process_invoice_image()` — Función principal de procesamiento OCR |
| `facturas/views.py` | Vista `OCRUploadView` | Vista para cargar la imagen |
| `templates/facturas/ocr_upload.html` | — | Template del formulario de carga |
| `templates/facturas/ocr_result.html` | — | Template de resultados del OCR |

---

## 2. Motor de Conciliación Automática con Porcentaje de Confianza

**Descripción:** El sistema ejecuta un algoritmo de conciliación que cruza automáticamente las facturas contra los registros de pago y certificados bancarios. Para cada factura, calcula un porcentaje de confianza basado en múltiples criterios: coincidencia de referencia (+40%), coincidencia de monto (+30%), existencia de certificado bancario (+20%) y verificación del certificado (+10%). Según el porcentaje, clasifica la factura como EXACTA (>=90%), PARCIAL (50-89%), INCONSISTENTE (20-49%) o NO_ENCONTRADA (<20%).

**Archivos de implementación:**

| Archivo | Línea | Descripción |
|---------|-------|-------------|
| `conciliacion/services.py` | Línea 11 | `run_reconciliation()` — Motor principal de conciliación |
| `conciliacion/views.py` | Línea 38 | `RunReconciliacionView` — Vista para ejecutar la conciliación |
| `templates/conciliacion/run.html` | — | Template del formulario de ejecución |
| `templates/conciliacion/detail.html` | — | Template de resultados detallados |

---

## 3. Generación de Reportes PDF

**Descripción:** El sistema genera reportes en formato PDF utilizando ReportLab. Se pueden generar tres tipos de reportes: reporte de facturas (listado con montos y estados), reporte de conciliación (resultados del proceso con estadísticas) y reporte de proveedores (información de proveedores con cantidad de facturas). Los PDFs se generan en memoria y se descargan directamente al navegador.

**Archivos de implementación:**

| Archivo | Línea | Descripción |
|---------|-------|-------------|
| `core/services/pdf_generator.py` | Línea 59 | `generate_facturas_report()` — Reporte de facturas |
| `core/services/pdf_generator.py` | Línea 76 | `generate_conciliacion_report()` — Reporte de conciliación |
| `core/services/pdf_generator.py` | Línea 95 | `generate_proveedores_report()` — Reporte de proveedores |
| `core/views.py` | Línea 83 | `ReportsView` — Vista que coordina la generación |
| `templates/reports/index.html` | — | Template con opciones de descarga |

---

## 4. Envío de Resumen por Correo Electrónico

**Descripción:** El sistema permite enviar un resumen de la conciliación por correo electrónico a los destinatarios especificados. El correo incluye estadísticas generales (total de facturas, facturas conciliadas, porcentaje de éxito), resumen de facturas por estado y resumen del proceso de conciliación. Se utiliza el backend de email de Django, configurable para SMTP en producción.

**Archivos de implementación:**

| Archivo | Línea | Descripción |
|---------|-------|-------------|
| `core/services/email_service.py` | Línea 8 | `send_reconciliation_summary()` — Función de envío de correo |
| `core/views.py` | Vista `EmailSummaryView` | Vista para el formulario de envío |
| `templates/reports/email_form.html` | — | Template del formulario de correo |

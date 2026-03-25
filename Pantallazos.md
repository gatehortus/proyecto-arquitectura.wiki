# Pantallazos — VeriPay

Capturas de las 3 secciones más importantes de la aplicación.

---

## 1. Dashboard Principal

El dashboard muestra los KPIs principales del sistema: proveedores registrados, facturas pendientes, monto pendiente total y conciliaciones ejecutadas. Incluye gráficos interactivos: distribución de facturas por estado (gráfico de dona) y pagos recientes por fecha (gráfico de barras).

**Ruta:** `/`

![Dashboard Principal](screenshot_dashboard.png)

---

## 2. OCR - Lectura de Facturas

La sección de OCR permite al usuario cargar una imagen de factura (JPG, PNG, PDF) mediante drag & drop o selección de archivo. El sistema procesa la imagen con Tesseract OCR y extrae automáticamente: número de factura, monto total y fecha de emisión, junto con un porcentaje de confianza.

**Ruta:** `/facturas/ocr/`

![OCR Lectura de Facturas](screenshot_ocr.png)

---

## 3. Detalle de Conciliación

La sección de conciliación muestra el resultado del cruce automático entre facturas, pagos y certificados bancarios. Presenta KPIs del proceso (total facturas, conciliadas, pendientes, estado) y una tabla detallada con cada factura, su tipo de coincidencia (Exacta, Parcial, No encontrada), porcentaje de confianza con barra visual, referencia de pago y observaciones.

**Ruta:** `/conciliacion/`

![Detalle de Conciliación](screenshot_conciliacion.png)

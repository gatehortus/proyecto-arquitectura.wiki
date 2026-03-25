# Pantallazos — VeriPay

Capturas de las 3 secciones más importantes de la aplicación.

---

## 1. Dashboard Principal

El dashboard muestra los KPIs principales del sistema: total de facturas, facturas pendientes, facturas conciliadas y total de proveedores. Incluye gráficos interactivos (distribución por estado y montos por proveedor) y tablas con las facturas y conciliaciones más recientes.

**Ruta:** `/`

> *Para agregar los pantallazos, capture las imágenes de la aplicación corriendo y agréguelas editando esta página del wiki.*

---

## 2. Procesamiento OCR de Facturas

La sección de OCR permite al usuario cargar una imagen de factura y ver los datos extraídos automáticamente: número de factura, monto y fecha, junto con el porcentaje de confianza del reconocimiento.

**Ruta:** `/facturas/ocr/`

---

## 3. Ejecución de Conciliación

La sección de conciliación muestra el proceso de cruce automático entre facturas, pagos y certificados bancarios. El detalle muestra cada factura con su estado asignado, el porcentaje de confianza y las coincidencias encontradas.

**Ruta:** `/conciliacion/`

---

> **Para agregar capturas:**
> 1. Ejecute la aplicación con `docker-compose up`
> 2. Navegue a cada sección y tome un pantallazo
> 3. Edite esta página en GitHub Wiki y suba las imágenes directamente

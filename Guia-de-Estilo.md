# Guía de Estilo de Programación — VeriPay

Esta guía define las convenciones de codificación que todos los integrantes del equipo deben seguir al contribuir al proyecto VeriPay. Está basada en **PEP 8** (Python Enhancement Proposal 8), el estándar oficial de estilo para Python, con adaptaciones específicas para Django.

---

## 1. Nombrado

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| Variables y funciones | `snake_case` | `total_pagos`, `calcular_confianza()` |
| Clases y Modelos | `PascalCase` | `RegistroPago`, `CertificadoBancario` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_CONFIANZA`, `ESTADO_PAGADA` |
| Archivos Python | `snake_case.py` | `pdf_generator.py`, `email_service.py` |
| Templates HTML | `snake_case.html` | `factura_list.html`, `ocr_result.html` |
| URLs | `kebab-case` en la ruta | `/admin-panel/`, `/conciliacion/` |
| Apps Django | Sustantivo en plural o singular según contexto | `facturas`, `pagos`, `conciliacion`, `core` |

## 2. Estructura de Archivos

Cada app de Django debe contener como mínimo:

```
app_name/
├── __init__.py
├── models.py        # Modelos de la app
├── views.py         # Vistas (controladores)
├── urls.py          # Rutas de la app
├── forms.py         # Formularios (si aplica)
├── services.py      # Lógica de negocio (si aplica)
└── admin.py         # Configuración del admin
```

## 3. Imports

Orden de los imports (separados por línea en blanco):

1. Librería estándar de Python
2. Librerías de terceros
3. Imports de Django
4. Imports del proyecto

```python
# 1. Estándar
import os
from decimal import Decimal

# 2. Terceros
import pytesseract
from PIL import Image

# 3. Django
from django.db import models
from django.views.generic import ListView

# 4. Proyecto
from facturas.models import Factura
from core.services.pdf_generator import generate_facturas_report
```

## 4. Modelos

- Cada modelo debe tener un `class Meta` con `verbose_name` y `verbose_name_plural` en español.
- Definir `__str__()` en cada modelo para representación legible.
- Usar `choices` para campos con valores fijos (estados, tipos).
- Los campos `created_at` y `updated_at` deben usar `auto_now_add=True` y `auto_now=True`.
- Usar `related_name` explícito en ForeignKey.

```python
class Factura(models.Model):
    ESTADOS = [
        ('PENDIENTE', 'Pendiente'),
        ('PAGADA', 'Pagada'),
    ]
    proveedor = models.ForeignKey(Proveedor, on_delete=models.CASCADE, related_name='facturas')
    estado = models.CharField(max_length=20, choices=ESTADOS, default='PENDIENTE')
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        verbose_name = 'Factura'
        verbose_name_plural = 'Facturas'
        ordering = ['-created_at']

    def __str__(self):
        return f"Factura {self.numero_factura}"
```

## 5. Vistas

- Usar **Class-Based Views (CBVs)** de Django: `ListView`, `CreateView`, `UpdateView`, `DeleteView`, `DetailView`.
- Incluir `LoginRequiredMixin` en todas las vistas que requieren autenticación.
- Usar `UserPassesTestMixin` para verificar permisos de administrador.
- No colocar lógica de negocio en las vistas; delegarla a `services.py`.

## 6. Templates

- Todos los templates deben ser archivos `.html`.
- Todos los templates de páginas deben extender `base.html` (excepto `login.html`).
- Usar `{% block %}` para definir contenido variable.
- Usar template tags personalizados en `templatetags/` para formateo (ej. `veripay_tags.py`).
- Usar `{% include %}` para componentes reutilizables (`_sidebar.html`, `_navbar.html`, etc.).

## 7. Formularios

- No escribir HTML de formularios manualmente; usar Django Forms con widgets.
- Aplicar clases CSS de Bootstrap en los widgets del form.

```python
class FacturaForm(forms.ModelForm):
    class Meta:
        model = Factura
        fields = ['proveedor', 'numero_factura', 'monto_total']
        widgets = {
            'proveedor': forms.Select(attrs={'class': 'form-select'}),
        }
```

## 8. Comentarios y Autoría

- Cada archivo debe tener un comentario de autoría en la primera línea:

```python
# Autor: Equipo VeriPay
```

- Solo agregar comentarios cuando el código no es autoexplicativo.
- No dejar código comentado en commits.

## 9. Formato General

- Indentación: **4 espacios** (nunca tabs).
- Longitud máxima de línea: **120 caracteres**.
- Strings: preferir comillas simples `'texto'` para strings cortos, comillas dobles `"texto"` para textos con apóstrofes.
- Línea en blanco al final de cada archivo.
- Dos líneas en blanco entre funciones/clases a nivel de módulo.

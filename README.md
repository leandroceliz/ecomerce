# Monstro Mercado

Proyecto web e-commerce desarrollado con **Django**, con catálogo de productos, carrito de compras, favoritos, autenticación de usuarios y flujo de pago con Mercado Pago.

## Características

- Registro e inicio de sesión (Django Allauth, incluyendo proveedor Google)
- Listado de productos con búsqueda y filtros
- Publicación de productos por usuarios autenticados
- Carrito de compras con control de stock
- Favoritos por usuario
- Generación de pedidos y ticket de compra
- Integración con Mercado Pago
- Perfil de usuario editable

## Stack

- Python 3.11+
- Django 5.2
- SQLite (por defecto en local) / PostgreSQL (vía `DATABASE_URL` en despliegue)
- WhiteNoise para archivos estáticos

## Estructura principal

- `mymarket/`: configuración principal del proyecto Django
- `core/`: home y plantillas base
- `productos/`: catálogo, detalle, carrito, pedidos y pago
- `favoritos/`: favoritos por usuario
- `perfil/`: perfil de usuario
- `static/` y `media/`: recursos estáticos y subidas

## Requisitos

1. Python 3.11 o superior
2. Pip
3. (Opcional) entorno virtual

## Instalación local

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install -r requirements.txt
```

## Variables de entorno

Creá un archivo `.env` en la raíz del proyecto. Ejemplo mínimo:

```env
SECRET_KEY=tu_clave_secreta
DEBUG=True
DATABASE_URL=sqlite:///db.sqlite3
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
MERCADOPAGO_ACCESS_TOKEN=
SITE_URL=http://127.0.0.1:8000
```

> Nota: para producción, usar `DEBUG=False` y claves reales.

## Base de datos y ejecución

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Abrí: `http://127.0.0.1:8000/`

## Scripts útiles

- `build.sh`: instalación de dependencias, `collectstatic`, migraciones
- `scripts/populate_products.py`: carga de datos de productos (según implementación actual)

## Deploy (Render)

Este proyecto incluye `build.sh` para automatizar build y migraciones en Render.

Configuración sugerida:

- Build Command: `./build.sh`
- Start Command: `gunicorn mymarket.wsgi`

## Estado del proyecto

MVP funcional orientado a marketplace local. Puede extenderse con:

- panel de administración para vendedores
- webhook de confirmación de pago
- pruebas automáticas y CI

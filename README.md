Inventory Migration Tool (GSheets to MySQL)

Este script automatiza la migración de un inventario físico desde **Google Sheets/Excel** hacia una base de datos **MySQL**. 

El problema principal que resuelve es: **descarga masiva y vinculación de evidencias fotográficas** el script lee los enlaces de Google Drive del Excel, descarga las imágenes automáticamente al servidor local y guarda la referencia correcta en la base de datos.

## Características
* **Procesamiento de Datos con Pandas:** Limpieza de `NaN` y normalización de datos.
* **Web Scraping/Automation:** Conversión de enlaces de visualización de Google Drive a enlaces de descarga directa.
* **Gestión de Archivos:** Descarga y renombrado automático de imágenes para mantener consistencia (e.g., `foto1_id_item.jpg`).
* **Integración SQL:** Inserción transaccional de registros en MySQL usando `mysql.connector`.

## Tecnologías
* Python 3.x
* Pandas
* MySQL Connector
* Requests

## Pre-requisitos
1. Tener un servidor MySQL activo (ej. XAMPP).
2. Instalar las dependencias:
   ```bash
   pip install -r requirements.txt
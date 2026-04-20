# Extractor de Comisiones — JKPRO

Este proyecto es una herramienta web avanzada diseñada para automatizar la extracción y el procesamiento de datos de comisiones a partir de archivos PDF y Excel. La interfaz sigue una estética **Black & Gold** de alta gama, optimizada para una experiencia de usuario fluida y profesional.

## 🚀 Características Principales

- **Procesamiento Multi-formato:** Soporte completo para la lectura de archivos `.xlsx`, `.xls` y `.pdf`.
- **Detección Inteligente de Compañías:** Identifica automáticamente la procedencia del archivo basándose en el nombre del mismo.
- **Interfaz Premium:** Diseño minimalista y elegante utilizando fuentes *DM Sans* y *DM Mono*, con una paleta de colores sofisticada.
- **Gestión de Archivos en Tiempo Real:** Permite añadir, visualizar el tamaño y eliminar archivos de la cola de procesamiento antes de ejecutar la extracción.
- **Sin Dependencias de Servidor:** Todo el procesamiento ocurre en el lado del cliente (navegador) utilizando bibliotecas potentes como `xlsx.js` y `pdf.js`.

## 🛠️ Tecnologías Utilizadas

- **Frontend:** HTML5, CSS3 (Variables personalizadas, Flexbox) y JavaScript (ES6+).
- **Librerías Externas:**
  - [SheetJS (XLSX)](https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js): Para la manipulación y lectura de hojas de cálculo.
  - [PDF.js](https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js): Para el renderizado y extracción de texto de documentos PDF.
- **Tipografía:** Google Fonts (DM Sans & DM Mono).

## 📂 Estructura del Archivo

El archivo `indexv4.html` es una aplicación de página única (SPA) que contiene:
1.  **Estilos (CSS):** Definición de la identidad visual "JKPRO", incluyendo estados de botones, contenedores de archivos y animaciones sutiles.
2.  **Interfaz (HTML):** Un área de carga dinámica, lista de archivos procesables y botones de acción.
3.  **Lógica (JavaScript):**
    - Funciones de detección de compañía (`detectCompany`).
    - Renderizado dinámico de la lista de archivos (`renderFiles`).
    - Lógica de actualización de la barra de acciones y estados de procesamiento.

## 📖 Cómo Usar

1. Abre el archivo `indexv4.html` en cualquier navegador moderno.
2. Arrastra o selecciona los archivos de comisiones que deseas procesar.
3. Verifica que el sistema haya identificado correctamente la compañía (o aparecerá como "sin identificar").
4. Haz clic en el botón de procesar para iniciar la extracción de datos.

---
*Desarrollado por Juan Carlos Guerrero Mosquera — ML Engineer & Financial Technologist.*

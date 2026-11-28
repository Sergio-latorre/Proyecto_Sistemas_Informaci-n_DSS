# Sistema de Información de Inventario y Apoyo a la Decisión (DSS) — Catálogo de Laptops

**App:** https://proyecto-sistemas-informacion-reporte.onrender.com
**Repositorio:** https://github.com/Sergio-latorre/Proyecto_Sistemas_Informaci-n_DSS/tree/main

**Necesidad:** La organización requiere evaluar la disponibilidad de equipos, los precios promedio en dolares (USD) y la brecha frente al presupuesto máximo elegido por los usuarios por unidad según capacidad de RAM para apoyar decisiones de compra de los usuarios y ayudarles a comprar el mejor ordenado

**Tipo:** DSS
**Quién decide:** el responsable de compras e inventario, quien utiliza el tablero para comparar opciones por marca.

## 2. Los cinco componentes del Sistema de Información
* **Personas:** el encargado de compras e inventario que consulta el catálogo, ajusta parámetros de evaluación y registra nuevos equipos.
* **Procesos:** consulta operativa de equipos por capacidad de RAM, análisis comparativo de precios en dolares (USD) y disponibilidad por marca, evaluación de umbral presupuestal (Rango maximo de compra) y registro de nuevas laptops.
* **Datos:** registros de marcas y laptops (modelo, marca, precio en USD, memoria RAM en GB y almacenamiento SSD en GB) almacenados en SQLite mediante `esquema.sql` y `semilla.sql`.
* **Software:** aplicación web interactiva desarrollada en Python con Solara, `pandas`, `matplotlib` y SQLite (`app.py`, `datos.py`, `vista_encabezado.py`, `vista_operativa.py`, `vista_mis.py` y `vista_registro.py`).
* **TIC (Hardware y redes):** servidor/contenedor en la nube (Render con Docker), navegador web del usuario y repositorio público en GitHub para control de versiones y publicación.

## 3. Proceso

1. Seleccionar la capacidad de RAM deseada en el filtro operativo del tablero.
2. Consultar los equipos disponibles y revisar la disponibilidad por marca en la vista operativa.
3. Revisar en el reporte los precios promedio en dolares (USD), la brecha frente al presupuesto y los gráficos correspondientes.
4. Identificar las marcas dentro del presupuesto y con disponibilidad adecuada para tomar la decisión de compra.
5. Registrar nuevas laptops mediante el formulario cuando corresponda, validando los datos ingresados.

### Otros sistemas ue integra la aplicación indirectamente 
El sistema integra funciones de **TPS** (registro validado de nuevos equipos en el catálogo), **MIS** (reportes estructurados por marca con cantidades y precios promedio) y **DSS** (reglas y umbrales de presupuesto en USD y análisis de brecha para apoyar decisiones de compra).


## 4. Cómo se usa
1. Abre la dirección pública de la aplicación en el navegador (Cabe aclarar que se puede demorar debido a que Render vuelve a activar la aplicación)
2. Selecciona o ingresa la capacidad de RAM en la sección de consulta para filtrar los laptops y observar la disponibilidad por marca.
3. En la sección de reporte/DSS, revisa la tabla de evaluación por marca, utiliza los controles independientes del primer gráfico y compara precios frente al presupuesto en USD.
4. Usa el formulario de registro para agregar nuevos equipos y verifica el mensaje de confirmación o validación.

## Datos personales (Ley 1581 de 2012)
La aplicación almacena información técnica de laptops, como modelo, precio, memoria RAM y marca.
No se recolectan datos personales de personas naturales, tales como nombres, correos electrónicos,
documentos de identidad, direcciones o números telefónicos. Por esta razón, la información gestionada
corresponde a datos de productos y no a datos personales protegidos por la Ley 1581 de 2012.

## 5. Fuente de los datos
* **Fuente y fecha de consulta:** extracto de 160 registros de laptops en 7 marcas (`HP`, `Dell`, `Lenovo`, `Asus`, `Acer`, `Apple`, `MSI`) con precios convertidos a USD, preparado y cargado en `semilla.sql` en noviembre de 2026 con fines académicos.
  
## 6. Uso de IA
Se utilizó un asistente de inteligencia artificial (Gemini) con el fin de ayudarme a corregir errores de codigo, dar una opinión sin sesgos sobre el aplicativo y como iba quedando,
ademas fue util en el momento de ayudarme a identificar errores al correrlo en el render. 


## 7. Cómo correrla en tu equipo
1. Activa el entorno correspondiente y ve a la carpeta donde está `app.py`.
2. Ejecuta `solara run app.py` y abre la dirección local que muestre la terminal en el navegador.

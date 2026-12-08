---
layout: default
title: "09 · CNC con lápiz 3D"
nav_order: 9
permalink: /09-cnc/
---

# 09 — CNC con lápiz 3D

<div class="cnc-tags"><span>Ingeniería en Mecatrónica</span><span>Diseño y fabricación digital</span><span>Proyecto completo</span></div>

## Introducción

Este proyecto consiste en el diseño y la construcción progresiva de una **máquina CNC cartesiana de tres ejes (X, Y y Z)**. La propuesta parte de una estructura de perfiles de aluminio y mecanismos de desplazamiento que permiten controlar la posición de una herramienta.

La principal modificación respecto de una CNC de dibujo convencional será **adaptar un lápiz 3D** en lugar de un lápiz común. Así, en vez de trazar únicamente sobre una superficie, la herramienta depositará filamento siguiendo una trayectoria programada para formar capas sucesivas.

La arquitectura se toma como referencia del siguiente trabajo:

[Referencia CNC — Huber Girón](https://hubergiron.github.io/cnc/)

## 1. Arquitectura de la CNC

La máquina está planteada con **tres movimientos lineales independientes**, que después se coordinan mediante instrucciones de control:

| Eje | Movimiento | Función |
|:--|:--|:--|
| **X** | Horizontal | Desplazar la herramienta lateralmente |
| **Y** | Hacia adelante y atrás | Recorrer la profundidad del área de trabajo |
| **Z** | Vertical | Subir o bajar la herramienta respecto de la superficie |

Los ejes **X e Y** permitirán seguir el contorno de una figura. El eje **Z** se utilizará para separar la herramienta de la superficie y, en la aplicación propuesta, incrementar la altura entre capas.

<div class="cnc-workflow">
  <div><strong>Diseño digital</strong><span>Geometría y trayectoria</span></div>
  <div><strong>Movimiento XYZ</strong><span>Transmisión mecánica</span></div>
  <div><strong>Lápiz 3D</strong><span>Depósito de filamento</span></div>
</div>

### Revisión del diseño 3D

El uso de modelos y archivos **STL** ayuda a visualizar soportes, perforaciones, rebajes y zonas de ensamble antes de fabricar una pieza. La siguiente imagen corresponde a la visualización de un componente en un visor 3D; no representa por sí sola una prueba de impresión terminada.

<figure class="cnc-photo">
<img src="{{ '/assets/img/cnc-01-modelo-stl.jpg' | relative_url }}" alt="Modelo mecánico visualizado en un visor de archivos STL" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>cnc-01-modelo-stl.jpg</span></div>
<figcaption>Vista de un archivo STL en un visor 3D; referencia para revisar la geometría del componente.</figcaption>
</figure>

## 2. Materiales y componentes

Los materiales previstos para el proyecto se agrupan en tres categorías:

| Categoría | Componentes |
|:--|:--|
| **Electrónica y control** | Arduino UNO, CNC Shield V3, drivers A4988, motores paso a paso NEMA 17, fuente de alimentación y cable USB |
| **Mecánica** | Perfil de aluminio 2020, banda dentada GT2, poleas, husillo, piñón y cremallera, rodamientos, guías, soportes, tornillos y uniones |
| **Herramienta y fabricación** | Computadora, lápiz 3D, filamento, modelos STL y componentes impresos en 3D |

Esta lista describe el **sistema planeado**. Las fotografías disponibles documentan algunos de los elementos mecánicos; no se considera comprobada la instalación de todos los componentes electrónicos hasta disponer de evidencia de su montaje.

### Preparación de materiales

Los perfiles deben cortarse y ajustarse antes del ensamble. La precisión de las longitudes y la calidad de las uniones influyen en la alineación del bastidor y en el recorrido de sus carros.

<figure class="cnc-photo">
<img src="{{ '/assets/img/cnc-02-corte-perfiles.jpg' | relative_url }}" alt="Persona trabajando en el corte de un perfil de aluminio en el taller" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>cnc-02-corte-perfiles.jpg</span></div>
<figcaption>Preparación de un perfil de aluminio durante la fabricación de la estructura.</figcaption>
</figure>

### Materiales pendientes de fotografiar

Más adelante se muestra el motor paso a paso con su soporte y una vista de la CNC Shield con los módulos de control. Queda pendiente documentar por separado el Arduino UNO y el lápiz 3D, así como las pruebas eléctricas del conjunto.

## 3. Sistema mecánico

Los motores **NEMA 17** generan movimiento rotativo. Para convertirlo en desplazamiento lineal, se emplean transmisiones mecánicas y elementos de guiado. Siguiendo la arquitectura de referencia indicada para el proyecto, se propone:

- **Eje X — banda dentada GT2:** transmite el movimiento hacia el carro y resulta útil para desplazamientos relativamente rápidos.
- **Eje Y — husillo:** transforma el giro en avance lineal, con una relación de movimiento determinada por el paso del husillo.
- **Eje Z — piñón y cremallera:** se plantea para subir y bajar la herramienta.

Es importante distinguir ambos conceptos: **las guías** restringen la trayectoria y dan soporte; **las transmisiones** producen el avance. La correspondencia exacta de cada mecanismo con su eje se verificará durante el armado completo.

### Base y estructura de aluminio

La estructura utiliza perfiles de aluminio, con un diseño modular que facilita desmontar componentes y corregir su posición. La base debe mantener la geometría del conjunto para evitar esfuerzos indebidos sobre los carros y mecanismos de avance.

<figure class="cnc-photo">
<img src="{{ '/assets/img/cnc-03-estructura-base.jpg' | relative_url }}" alt="Vista frontal del bastidor de aluminio con varilla roscada y soportes" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>cnc-03-estructura-base.jpg</span></div>
<figcaption>Vista del bastidor y de la disposición inicial del elemento de avance.</figcaption>
</figure>

### Soportes y rodamientos

Los rodamientos y soportes fijan la posición de las piezas giratorias. Su alineación es importante para evitar rozamientos y pérdidas de movimiento durante las pruebas.

<figure class="cnc-photo wide">
<img src="{{ '/assets/img/cnc-04-rodamientos-soportes.jpg' | relative_url }}" alt="Detalle de rodamiento central y bloques de aluminio atornillados a un perfil" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>cnc-04-rodamientos-soportes.jpg</span></div>
<figcaption>Conjunto de sujeción y apoyo mecánico instalado sobre un perfil estructural.</figcaption>
</figure>

### Carro móvil y ruedas

El conjunto de ruedas permite guiar el carro sobre un perfil. Se deberán comprobar la separación, el contacto y la holgura de los componentes para que el desplazamiento sea uniforme.

<figure class="cnc-photo">
<img src="{{ '/assets/img/cnc-05-carro-ruedas.jpg' | relative_url }}" alt="Primer plano del carro con tres ruedas de guiado y soporte claro" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>cnc-05-carro-ruedas.jpg</span></div>
<figcaption>Detalle del sistema de ruedas y de la pieza de soporte del carro móvil.</figcaption>
</figure>

## 4. Diseño y fabricación de piezas en 3D

Para integrar los mecanismos se necesitan soportes y adaptadores diseñados según el espacio y las perforaciones disponibles. La impresión 3D permite fabricar estas piezas y modificar su geometría si el primer ajuste no resulta adecuado.

La imagen muestra la preparación de un archivo en una impresora **Creality**. Documenta el proceso de fabricación digital, no necesariamente la finalización exitosa de esa impresión.

<figure class="cnc-photo">
<img src="{{ '/assets/img/cnc-06-impresion-3d.jpg' | relative_url }}" alt="Pantalla de impresora Creality con archivo de base y ruedas cargado" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>cnc-06-impresion-3d.jpg</span></div>
<figcaption>Archivo de una pieza mecánica preparado en la impresora 3D.</figcaption>
</figure>

## 5. Adaptación del lápiz 3D

La modificación central del proyecto consiste en **sustituir el lápiz convencional por un lápiz 3D sujeto al eje Z**. El soporte deberá mantener la herramienta estable y permitir que la punta alcance la superficie de trabajo sin interferir con los demás componentes.

A diferencia de un lápiz ordinario, el lápiz 3D **deposita filamento**. Por ello será necesario relacionar la velocidad de avance de X e Y con la velocidad de salida del material, la altura de la punta y el tiempo de enfriamiento.

Como punto de partida, se propone una **altura de capa de aproximadamente 1 mm**. Al terminar la trayectoria de una capa, el eje Z subiría esa distancia antes de comenzar la siguiente. Este valor es una **meta inicial de prueba**, no un parámetro validado: puede necesitar ajustes según el lápiz, el tipo de filamento y el diámetro del material depositado.

### Modelo digital asociado al soporte del lápiz 3D

La siguiente imagen muestra un modelo tridimensional adicional compartido para la etapa de adaptación de la herramienta. Esta referencia visual permite estudiar su geometría antes de decidir cómo fijar el lápiz 3D al carro del eje Z. **Todavía se requiere comprobar el ajuste con las dimensiones reales del lápiz y del soporte.**

<figure class="cnc-photo">
<img src="{{ '/assets/impresion3d/image-1794968722488.jpg' | relative_url }}" alt="Modelo tridimensional en visor digital compartido para el desarrollo de la sujeción del lápiz 3D" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Imagen pendiente de subir</strong><span>image-1794968722488.jpg</span></div>
<figcaption>Referencia digital del diseño asociado a la adaptación de la herramienta. El soporte definitivo se validará sobre la máquina.</figcaption>
</figure>

### Ensamble de la estructura superior

La siguiente imagen presenta el estado de uno de los montajes realizados: perfiles verticales, travesaño, ruedas de guiado y un motor paso a paso. Las pruebas de comunicación y depósito de material se documentan en las secciones posteriores.

<figure class="cnc-photo">
<img src="{{ '/assets/img/cnc-07-ensamble-actual.jpg' | relative_url }}" alt="Estructura CNC con motor paso a paso y carro superior de ruedas" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>cnc-07-ensamble-actual.jpg</span></div>
<figcaption>Vista del ensamble mecánico en una de sus etapas más avanzadas.</figcaption>
</figure>

### Evidencia adicional del diseño CAD y ensamble

Estas fotografías documentan otras piezas creadas en **SolidWorks** y el progreso del montaje físico. Se conserva la distinción entre modelos digitales y componentes instalados, ya que las imágenes muestran etapas diferentes del proyecto.

#### Diseño de componentes de sujeción

Los modelos CAD permiten revisar la forma de los soportes, la distribución de perforaciones y su relación con otros elementos del conjunto. El diseño del soporte del lápiz 3D considera también su posición en el carro del eje Z.

<figure class="cnc-photo">
<img src="{{ '/assets/cnc-avances/IMG-20261202-WA0009.jpg' | relative_url }}" alt="Pieza de sujeción ovalada con tres perforaciones, diseñada en SolidWorks" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>IMG-20261202-WA0009.jpg</span></div>
<figcaption>Diseño de una placa de unión en SolidWorks, con alojamiento central y perforaciones para fijación.</figcaption>
</figure>

<figure class="cnc-photo">
<img src="{{ '/assets/cnc-avances/IMG-20261202-WA0010.jpg' | relative_url }}" alt="Placa alargada roja con perforaciones y soporte lateral en SolidWorks" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>IMG-20261202-WA0010.jpg</span></div>
<figcaption>Modelo CAD de una placa de montaje con perforaciones y soporte inferior.</figcaption>
</figure>

<figure class="cnc-photo">
<img src="{{ '/assets/cnc-avances/IMG-20261202-WA0011.jpg' | relative_url }}" alt="Soporte acodado de lápiz 3D con perforaciones y ranuras en SolidWorks" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>IMG-20261202-WA0011.jpg</span></div>
<figcaption>Diseño de soporte para la adaptación de la herramienta al sistema de movimiento.</figcaption>
</figure>

#### Avance del bastidor y sus mecanismos

En el proceso de ensamble se observa la colocación de perfiles de aluminio, escuadras, tornillería y una varilla de avance. La vista lateral complementa la vista frontal de la base presentada anteriormente y permite apreciar la integración del marco superior.

<figure class="cnc-photo">
<img src="{{ '/assets/cnc-avances/IMG-20261202-WA0008.jpg' | relative_url }}" alt="Estructura CNC con bastidor vertical de perfiles de aluminio" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>IMG-20261202-WA0008.jpg</span></div>
<figcaption>Integración de las columnas y el travesaño superior, vista lateral del bastidor.</figcaption>
</figure>

#### Componente de accionamiento

La evidencia siguiente muestra un motor paso a paso unido a una pieza impresa, junto con el cableado y componentes de guiado. Corresponde a la preparación del mecanismo; todavía es necesario documentar la instalación y prueba de funcionamiento sobre la máquina.

<figure class="cnc-photo">
<img src="{{ '/assets/cnc-avances/IMG-20261202-WA0007.jpg' | relative_url }}" alt="Motor paso a paso con cableado y soporte impreso para carro de CNC" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>IMG-20261202-WA0007.jpg</span></div>
<figcaption>Conjunto de motor, cableado y soporte fabricado para el sistema móvil.</figcaption>
</figure>

#### Video del montaje

La grabación original registra una etapa del desarrollo de la CNC. Se enlaza **sin recompresión ni modificación del archivo**, conservando la calidad con la que fue subida al repositorio.

<figure class="cnc-photo wide">
<video controls playsinline preload="metadata" style="display:block;width:100%;height:auto;max-height:650px;background:#10151b;border-radius:12px">
<source src="{{ '/assets/cnc-avances/VID-20261202-WA0012.mp4' | relative_url }}" type="video/mp4">
Tu navegador no puede reproducir el archivo.
</video>
<figcaption>Registro audiovisual original del proceso de montaje y ajustes de la CNC.</figcaption>
</figure>

## 6. Hardware y conexiones

Para controlar los tres ejes se plantea utilizar un **Arduino UNO**, una **CNC Shield V3**, **drivers A4988** y motores **NEMA 17**.

- **Arduino UNO:** ejecutará el firmware que interpreta las órdenes de movimiento.
- **CNC Shield V3:** permitirá instalar los drivers y conectar los motores de los ejes X, Y y Z.
- **Drivers A4988:** controlarán las señales de paso y dirección, además de permitir seleccionar microstepping.
- **Motores NEMA 17:** producirán el giro de los mecanismos de transmisión.
- **Fuente externa:** alimentará los motores; el cable USB se utilizará para programar y establecer comunicación con la computadora.

Antes de energizar el equipo se deberá comprobar el cableado, ajustar la limitación de corriente de los A4988 conforme al motor utilizado y verificar la alimentación adecuada de los distintos componentes.

### Detalle de la transmisión y electrónica

En la fotografía se aprecia el soporte impreso que sujeta la polea, la banda dentada GT2 sobre el perfil superior y la tarjeta de control con sus módulos y cableado. Esta evidencia documenta el montaje de los componentes, sin confirmar por sí sola la calibración de los tres ejes.

<figure class="cnc-photo">
<img src="{{ '/assets/cnc-avances/IMG-20261202-WA0021.jpg' | relative_url }}" alt="Soporte de la polea, banda dentada y tarjeta de control CNC en el montaje" loading="lazy" decoding="async">
<figcaption>Detalle del soporte impreso, la polea, la banda dentada y la electrónica de control durante el montaje.</figcaption>
</figure>

## 7. Software

El sistema de control utiliza **Arduino IDE, GRBL 1.1 y OpenBuilds CONTROL**.

### 7.1 Arduino IDE

Arduino IDE sirve para cargar el firmware en el Arduino UNO. El procedimiento previsto es:

1. Conectar el Arduino a la computadora con el cable USB.
2. Seleccionar la placa **Arduino UNO** y el puerto correspondiente.
3. Instalar GRBL en la versión que se utilizará.
4. Abrir el ejemplo de carga, normalmente **Archivo → Ejemplos → grbl → GrblUpload**, y cargarlo en la placa.

La comunicación con el controlador se documenta en las evidencias de OpenBuilds CONTROL.

### 7.2 GRBL 1.1

**GRBL** es el firmware que recibe comandos **G-code** y genera las señales necesarias para accionar los motores paso a paso.

Entre los parámetros que será necesario configurar están los **pasos por milímetro**, la velocidad máxima y la aceleración de cada eje. Estos valores dependen del motor, el microstepping y las dimensiones de las transmisiones; no se deben copiar sin comprobarlos en el prototipo.

### 7.3 OpenBuilds CONTROL

**OpenBuilds CONTROL** permite comunicarse con la máquina para:

- Establecer conexión con el Arduino y GRBL.
- Mover manualmente los ejes X, Y y Z.
- Comprobar el sentido y el recorrido de los motores.
- Ajustar parámetros de funcionamiento.
- Cargar y ejecutar archivos G-code con las trayectorias previstas.

Se enviaron órdenes de desplazamiento incremental como parte de las pruebas de control.

### Evidencia de conexión y control

Se estableció comunicación con el controlador a través del puerto **COM6** en OpenBuilds CONTROL v1.0.390 y se cargó el archivo de trayectoria `CUADRADO PRUEBA.nc`.

<figure class="cnc-photo wide">
<img src="{{ '/assets/cnc-avances/IMG-20261203-WA0008.jpg' | relative_url }}" alt="OpenBuilds CONTROL conectado a COM6 con archivo de prueba cargado" loading="lazy" decoding="async">
<figcaption>Interfaz de OpenBuilds CONTROL durante la preparación de la trayectoria de prueba.</figcaption>
</figure>

La consola serial registra comandos de desplazamiento incremental en los ejes Y y Z, con respuestas `ok` del controlador. Por ejemplo, `$J=G91 G21 Z0.1 F60` solicita un desplazamiento relativo de 0.1 mm en Z a 60 mm/min. Estas respuestas confirman la recepción de las órdenes, aunque no sustituyen una medición física de la precisión.

<figure class="cnc-photo wide">
<img src="{{ '/assets/cnc-avances/IMG-20261203-WA0009.jpg' | relative_url }}" alt="Consola de GRBL con comandos de desplazamiento incremental y respuestas ok" loading="lazy" decoding="async">
<figcaption>Registro de comunicación y comandos de movimiento en los ejes Y y Z.</figcaption>
</figure>


### Programación y simulación de la trayectoria

Para la prueba del cuadrado se preparó un programa en G-code con tres capas. Se utilizaron desplazamientos relativos (`G91`), unidades en milímetros (`G21`) y avance por minuto (`G94`). Cada capa contempla un incremento de 0.5 mm en Z y un recorrido cuadrado de 2 × 2 mm en X e Y, a una velocidad programada de 30 mm/min.

{% assign cnc_archivos = site.static_files | map: "path" %}
{% if cnc_archivos contains "/assets/cnc-avances/19608.jpg" %}
<figure class="cnc-photo wide">
<img src="{{ '/assets/cnc-avances/19608.jpg' | relative_url }}" alt="Editor de G-code con programa de tres capas para la prueba del cuadrado" loading="lazy" decoding="async">
<figcaption>Código G de la trayectoria de prueba, organizado en tres capas.</figcaption>
</figure>
{% endif %}

{% if cnc_archivos contains "/assets/cnc-avances/19609.jpg" %}
<figure class="cnc-photo wide">
<img src="{{ '/assets/cnc-avances/19609.jpg' | relative_url }}" alt="Visualización de la trayectoria cuadrada en OpenBuilds CONTROL" loading="lazy" decoding="async">
<figcaption>Visualización de la trayectoria programada en OpenBuilds CONTROL antes de la ejecución.</figcaption>
</figure>
{% endif %}

## 8. Pruebas y resultados

### Prueba inicial de depósito de filamento

Se realizó una prueba preliminar de depósito de material con el lápiz 3D. En el resultado se observan dos trazos de filamento morado y acumulaciones de material en sus extremos. Esto permite identificar aspectos por mejorar, como la coordinación entre avance y extrusión, la altura de la punta y la uniformidad del trazo.

<figure class="cnc-photo">
<img src="{{ '/assets/cnc-avances/IMG-20261203-WA0005.jpg' | relative_url }}" alt="Trazos de filamento morado depositados sobre la superficie de trabajo" loading="lazy" decoding="async">
<figcaption>Resultado preliminar del depósito de filamento; se observan trazos y acumulaciones en los extremos.</figcaption>
</figure>

### Video de prueba de funcionamiento

<figure class="cnc-photo wide">
<video controls playsinline preload="metadata" style="display:block;width:100%;height:auto;max-height:650px;background:#10151b;border-radius:12px">
<source src="{{ '/assets/cnc-avances/VID-20261203-WA0006.mp4' | relative_url }}" type="video/mp4">
Tu navegador no puede reproducir el archivo.
</video>
<figcaption>Registro audiovisual de las pruebas de funcionamiento de la CNC, conservado sin recompresión.</figcaption>
</figure>

### Video adicional de funcionamiento

<figure class="cnc-photo wide">
<video controls playsinline preload="metadata" style="display:block;width:100%;height:auto;max-height:650px;background:#10151b;border-radius:12px">
<source src="{{ '/assets/cnc-avances/VID-20261203-WA0015.mp4' | relative_url }}" type="video/mp4">
Tu navegador no puede reproducir el archivo.
</video>
<figcaption>Registro adicional del funcionamiento de la CNC.</figcaption>
</figure>

### Ajustes posteriores

- Calibrar los desplazamientos de los tres ejes mediante mediciones físicas.
- Ajustar la altura del lápiz y coordinar la velocidad de avance con el depósito de filamento.
- Mejorar la uniformidad del trazo y la repetibilidad de las trayectorias.
- Validar la fabricación por capas antes de considerar terminada la impresión tridimensional.

## Conclusión

La construcción de esta CNC permitió integrar diseño mecánico, fabricación digital, electrónica y programación. Se documentó el ensamble de la estructura, la comunicación con el controlador mediante OpenBuilds CONTROL y una prueba preliminar de depósito de filamento.

Las pruebas permiten identificar oportunidades de mejora en la precisión del movimiento y la uniformidad del material depositado. La fabricación multicapa requiere todavía una validación adicional.

**Autor:** Leonardo García Contreras  
**Área:** Ingeniería en Mecatrónica · diseño mecánico · electrónica · impresión 3D  
**Estado:** completo.

<style>
.cnc-tags{display:flex;flex-wrap:wrap;gap:9px;margin:12px 0 24px}
.cnc-tags span{font-size:.81rem;padding:5px 11px;border:1px solid #bed0d7;border-radius:50px;background:#eef4f6;color:#46616a}
.cnc-photo{max-width:610px;width:100%;margin:18px auto 30px;text-align:center}
.cnc-photo.wide{max-width:900px}
.cnc-photo img{display:block;width:100%;height:auto;object-fit:contain;max-height:800px;background:#edf2f4;border:1px solid #d7e0e5;border-radius:12px}
.cnc-photo figcaption{font-size:.92rem;line-height:1.55;color:#53636d;margin:9px auto}
.cnc-photo .placeholder{display:none;min-height:175px;padding:30px 14px;box-sizing:border-box;background:#f4f8fa;border:1px dashed #aac0ca;border-radius:12px;color:#486473;flex-direction:column;justify-content:center;gap:8px}
.cnc-photo.missing .placeholder{display:flex}
.cnc-photo .placeholder strong{font-size:1rem}
.cnc-photo .placeholder span{font:12px monospace;overflow-wrap:anywhere}
.cnc-next{background:#f4f8fa;border-left:3px solid #7898a8;padding:15px 18px;border-radius:6px;margin:18px 0}
@media(max-width:650px){.cnc-photo img{max-height:none}.cnc-tags span{font-size:.75rem}}

.cnc-section-note{padding:15px 17px;border-left:3px solid #7e9ba7;background:#f3f8fa;border-radius:6px;margin:18px 0}
.cnc-steps{counter-reset:cnc-step}
.cnc-workflow{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,165px),1fr));gap:10px;margin:15px 0 24px}
.cnc-workflow div{padding:13px 15px;border:1px solid #cbd9df;border-radius:8px;background:#f4f8fa}
.cnc-workflow strong{display:block;color:#354d5a;margin-bottom:4px}
.cnc-workflow span{font-size:.85rem;color:#55656f}
</style>

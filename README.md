<p align="center"><img src="docs/img/inicio.jpg" width="230"> <img src="docs/img/mapa_57.jpg" width="230"> <img src="docs/img/widget_52.jpg" width="230"></p>

<p align="center"><a href="https://t.me/ElJineteDelVientoDev"><img src="https://img.shields.io/badge/Soporte_en_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" height="36" alt="Soporte en Telegram"></a></p>

# Open Radar Detector Lite · versión beta

> **Es una versión de prueba**: puede tener fallos. Si encuentras uno, cuéntalo en el [grupo de Telegram](https://t.me/ElJineteDelVientoDev): di qué estabas haciendo, el modelo de móvil y su versión de Android, y añade una captura si puedes.

**Descargar:** [OpenRadarLite-beta-23.apk](OpenRadarLite-beta-23.apk) · 23/12/2026

**Novedades:**

- Cono de detección ajustable: solo avisan los radares que entran en él, y se puede ver en el mapa.
- No repite el primer aviso al hacer una rotonda.
- "Has pasado el radar" suena antes, una sola vez y solo con radares.
- El primer aviso ya no dice los metros: "Atención, radar fijo".
- Radares de tramo: dice tu velocidad media y avisa si superas el límite.
- Viajes: lista de los radares pasados, con la hora y tu velocidad.

Avisador de radares para Android, sin complicaciones: lo abres, pulsas **EMPEZAR** y te avisa de los radares y cámaras que multan.

Es la versión sencilla de [Open Radar Detector](https://github.com/Johan-88/Beta-OpenRadar). Se distingue por el icono verde y se pueden tener las dos a la vez.

**No detecta señales de radar.** Compara tu posición GPS con bases de datos de radares. Ninguna está siempre completa, así que respeta siempre los límites. La normativa sobre avisadores cambia según el país: compruébala antes de viajar.

## Índice

1. [Instalación](#instalación)
2. [Primer arranque](#primer-arranque)
3. [Pantalla principal](#pantalla-principal)
4. [Cómo avisa](#cómo-avisa)
5. [Fuera del mapa](#fuera-del-mapa)
6. [Ajustes](#ajustes)
7. [Viajes](#viajes)
8. [Diferencias con la completa](#diferencias-con-la-completa)
9. [Privacidad, datos y batería](#privacidad-datos-y-batería)
10. [Problemas frecuentes](#problemas-frecuentes)
11. [Créditos y licencias de los datos](#créditos-y-licencias-de-los-datos)

## Instalación

Necesitas **Android 8.0 o superior**.

1. Abre [OpenRadarLite-beta-23.apk](OpenRadarLite-beta-23.apk) y pulsa el botón de descarga (**Download raw file**).
2. Abre el `.apk` en el móvil y acepta instalar apps de origen desconocido.

Las versiones nuevas se instalan encima y conservan tus radares, ajustes y viajes.

## Primer arranque

<p><img src="docs/img/permisos.jpg" width="230"></p>

La app descarga sola los radares libres (Radares Open Source) y pide los permisos uno a uno:

| Permiso | Para qué sirve |
|---|---|
| Ubicación | Saber dónde estás. Imprescindible: elige "Precisa" |
| Notificaciones | Ver que está en marcha y el resumen del viaje |
| Mostrar sobre otras apps | El velocímetro flotante |
| Batería sin restricciones | Que Android no corte los avisos |

Todos se pueden dejar para luego con **Ahora no**. La ubicación se vuelve a pedir cada vez que abres la app; el resto, una sola vez. Los del Bluetooth solo se piden si activas esa opción.

### Si Android no te deja activar "Mostrar sobre otras apps"

Pasa sobre todo en Android 15 o superior, porque la app no se instala desde una tienda. La app te lo explica si ocurre:

1. Intenta activar el permiso. Android dirá que está restringido: toca **Aceptar**. Sin este paso, la opción del paso 3 no aparece.
2. Abre la **información de la app**: mantén pulsado su icono y toca **ⓘ**, o ve a **Ajustes > Aplicaciones**.
3. Toca los **tres puntos ⋮** de arriba, elige **Permitir ajustes restringidos** y confirma con tu huella o PIN. En algunos móviles la opción está más abajo, en esa misma pantalla.
4. Vuelve a la app y activa el permiso otra vez.

<p><img src="docs/img/tutorial_permiso.jpg" width="520"></p>

## Pantalla principal

<img src="docs/img/mapa_45.jpg" width="230" align="right">

- **EMPEZAR / PARAR:** pone en marcha o para los avisos. El mapa por sí solo no avisa.
- **Fecha de los radares:** tócala para abrir la página de [radares](#radares). Si ha fallado una descarga, se reintenta al tocarla.
- **Añadir Radares BBS:** sale hasta que la instales. Es recomendable: indica hacia dónde mira cada radar.
- **Mapa:** gira con tu rumbo. Si lo arrastras deja de seguirte, y con **◎** vuelve a centrarse en ti.
- **Cono azul:** lo que mira el detector. Solo avisan los radares que entran en él. Se ve con el detector en marcha.
- **Círculo de velocidad:** en los radares de tramo muestra también tu media.
- **Aviso en curso:** sale abajo solo cuando hay un radar. Tócalo, o toca el círculo de velocidad, para silenciarlo.
- **Tocar un radar:** dice su base, tipo y límite, y pinta un cono hacia el lado por el que se acercan los vehículos que vigila. Se quita al tocar otro radar o el mapa.
- **Línea verde discontinua:** tramo vigilado con posible radar móvil.

La pantalla se mantiene encendida mientras el detector está en marcha y tienes el mapa delante. Con el móvil en horizontal, los botones se ponen al lado del mapa.

<br clear="right">

<img src="docs/img/cono.jpg" width="230"> <img src="docs/img/noche.jpg" width="230">

A la izquierda, el cono de un radar al tocarlo, en rojo, y el tuyo, en azul. A la derecha, **de noche**: el mapa se oscurece solo, según la hora a la que se pone el sol donde estás.

## Cómo avisa

1. **Primer aviso**, a la distancia que elijas: "Atención, radar fijo. Límite 80". En los móviles dice "posible radar móvil", porque las bases marcan los sitios donde suele ponerse uno.
2. **Segundo aviso** a 250 metros. Si has elegido avisar a 300, solo hay uno.
3. **Pitido seguido** mientras superes el límite de ese radar o tramo.
4. **"Has pasado el radar"**, al dejarlo atrás. En los de tramo no lo dice.

**Solo avisa de lo que multa:** radares fijos, móviles, de túnel y de tramo, semáforos con cámara, y cámaras de STOP, cinturón y móvil. No avisa de puntos negros, controles de alcoholemia, zonas de bajas emisiones ni zonas de residentes.

**Solo avisa de lo que entra en el [cono](#cono-de-detección) que tienes delante** y del sentido correcto si la base lo indica. Los de Radares Open Source avisan en los dos sentidos, porque ese dato no es fiable en ella.

**En las rotondas** no repite el primer aviso: recuerda cada radar hasta que lo pasas o durante 2 minutos sin tenerlo delante.

En los **radares de tramo** dice tu velocidad media cada 2 kilómetros y al salir, y "Media superada" si pasa del límite, como mucho una vez por minuto.

En los **tramos con radar móvil** avisa al llevar unos segundos circulando por uno. Si pasan 30 segundos sin GPS, también lo dice.

## Fuera del mapa

<p><img src="docs/img/widget_52.jpg" width="230"></p>

Un velocímetro flotante se queda encima de cualquier app, como Google Maps. La pantalla la controla esa otra app.

- **Naranja:** radar cerca. **Rojo:** vas por encima de su límite. **Gris:** sin señal GPS.
- **Arrástralo** para moverlo y **tócalo** para silenciar el aviso en curso.

### Iniciar y apagar sin abrir la app

<p><img src="docs/img/accesos_rapidos.jpg" width="520"></p>

- **Widget de escritorio:** dice si el detector está en marcha y lo inicia o apaga con su botón. Tocar el resto abre la app. Si lo encoges a una casilla, queda solo el botón: verde para iniciar, rojo para apagar.
- **Ajustes rápidos:** el botón **Radares Lite**, en la barra de notificaciones, se ilumina con el detector en marcha. Mantenlo pulsado para abrir la app.

Se añaden en **Ajustes > Accesos rápidos**, o como cualquier otro widget o botón. Lo que inicias así solo se apaga a mano.

## Ajustes

<img src="docs/img/ajustes.jpg" width="230" align="right">

La barra de distancia está a la vista. Lo demás va por menús: cada fila dice cómo está puesta y se abre al tocarla. Todo se guarda solo.

- **¿A qué distancia te avisa?** Una barra de 300 a 1.000 metros. De fábrica, 500.
- **Cono de detección:** lo ancho que mira por delante.
- **Sonido:** voz, pitido o silencio.
- **Bluetooth del coche:** para que empiece sola.
- **Radares:** bases y duplicados.
- **Accesos rápidos:** añade el widget de escritorio y el botón de los ajustes rápidos. Ver [Iniciar y apagar sin abrir la app](#iniciar-y-apagar-sin-abrir-la-app).
- **Datos y licencias:** de dónde salen los datos.

<br clear="right">

### Cono de detección

<img src="docs/img/ajustes_cono.jpg" width="230">

- **Ancho:** de 10° a 45° a cada lado, 25° de fábrica. El dibujo cambia al mover la barra: en rojo, los radares que avisarían.
- **Más estrecho,** menos avisos de carreteras cercanas; en las curvas puede avisar más tarde. **Al máximo,** avisa de todo lo que tienes por delante.
- **Mostrar el cono en el mapa:** si lo apagas, sigue funcionando aunque no se vea.

### Sonido y Bluetooth

<img src="docs/img/sonido.jpg" width="230"> <img src="docs/img/bluetooth.jpg" width="230">

- **Sonido:** voz, pitido o silencio (solo en pantalla). Al elegir uno, suena una prueba.
- **Bluetooth del coche:** empieza sola al conectarse al dispositivo que marques y para a los 30 segundos de desconectarse. Si la iniciaste a mano, solo se para a mano.
  - **Estado** dice qué falta para que funcione y cómo arreglarlo. Lo más importante: ubicación en "Permitir todo el tiempo" y batería "Sin restricciones".
  - **Últimos intentos** guarda qué ha hecho y, si no ha empezado, por qué. Se queda en tu móvil. Si Android no la deja empezar, sale la notificación "Toca para iniciar el detector".

### Radares

<img src="docs/img/radares.jpg" width="230"> <img src="docs/img/duplicados.jpg" width="230">

**Bases**
- **⟳** actualiza una base. No hace falta hacerlo a mano: la app las pone al día sola al abrirla o al empezar, con wifi o con datos, y avisa con una notificación.
- **Añadir** descarga Radares BBS si aún no la tienes.
- **Importar otras bases de datos:** elige un archivo del móvil. Valen iGO, TomTom, Garmin, Sygic, RoadPilot, KML y GPX, sueltos o en `.zip`. Si puedes elegir, mejor RoadPilot: indica hacia dónde mira cada radar. No se actualizan solas.
- **🗑** borra una base. Radares Open Source no se puede borrar, porque es la que la app usa siempre.

**Duplicados** (con un ejemplo en [Usar varias bases a la vez](#usar-varias-bases-a-la-vez))
- **No repetir avisos:** si un radar está en varias bases, avisa una sola vez.
- **Prioridad y distancia:** avisa la primera de la lista. De fábrica: Radares BBS, las importadas y Radares Open Source. Se cambia con ▲ y ▼. La distancia para contar como el mismo radar va de 10 a 500 metros, 100 de fábrica. **Volver a los valores de fábrica** deja esta parte como al principio.

### Usar varias bases a la vez

Las bases **se suman**: si un radar solo está en una, avisa igual. La prioridad solo cuenta cuando **el mismo radar está en varias**: avisa la primera de la lista y las demás callan, para no oírlo dos veces.

**Ejemplo**, con Radares BBS primera y Radares Open Source segunda:

| Radar | Qué pasa |
|---|---|
| Solo en Radares BBS | Avisa |
| Solo en Radares Open Source | Avisa |
| En las dos | Avisa una vez, con el tipo y el límite de Radares BBS |

- **¿Cuál pongo primera?** La más actualizada y completa de tu zona, mejor si indica el límite y hacia dónde mira cada radar.
- **Cómo cambiar el orden:** **Ajustes > Radares > Prioridad y distancia**, con ▲ y ▼.
- **Cuándo son el mismo radar:** si son del mismo tipo y están a menos de 100 metros. Se cambia en esa misma pantalla. Si oyes dos veces el mismo, súbelo; si se calla uno que sí existe, bájalo.
- **En el mapa**, los repetidos salen pequeños y transparentes.

## Viajes

<p><img src="docs/img/viajes.jpg" width="230"></p>

Al parar sale una notificación con el resumen y se guarda en el historial: hora de inicio y fin, duración, kilómetros, radares pasados y velocidad media y máxima. Se ven mes a mes y se pueden borrar.

**Ver los radares** despliega la lista de los que has pasado, con la hora y tu velocidad en el punto más cercano; en rojo, si ibas por encima del límite. Los viajes guardados antes de esta versión no la tienen.

La media no cuenta las paradas. Los viajes de menos de 300 metros no se guardan.

<p><img src="docs/img/resumen.jpg" width="230"></p>

## Diferencias con la completa

| | Lite | Completa |
|---|---|---|
| Descarga de radares | Sola | Pregunta antes |
| Límite de la vía | No | Sí |
| Modo noche del mapa | Automático | No |
| Distancia de aviso | Una para todos | También por tipo y velocidad |
| Elegir categorías, colores y sonidos | No | Sí |
| Margen sobre el límite y silenciar en llamadas | No | Sí |
| Inicio por velocidad | No | Sí |
| Descarga | Menos de 2 MB | Unos 15 MB |

## Privacidad, datos y batería

- **La app no envía tu posición para avisarte:** los radares se consultan en el propio móvil. No hay cuentas ni publicidad.
- **El mapa sí usa internet:** descarga las imágenes de la zona que ves de los servidores de OpenStreetMap, que por tanto saben qué zona consultas.
- **Los viajes** se guardan en el móvil, sin el recorrido.
- **Batería:** con el detector en marcha el GPS está siempre encendido. En trayectos largos conviene cargar el móvil.

## Problemas frecuentes

| Qué pasa | Qué hacer |
|---|---|
| No avisa | Comprueba que pone PARAR y que hay fecha de radares. Toca el radar en el mapa: su cono dice qué lado vigila. Si avisa tarde en las curvas, ensancha tu [cono de detección](#cono-de-detección) |
| Pone "No se han podido descargar los radares" | Revisa la conexión y toca ese texto |
| Se para sola | Pon la batería en "Sin restricciones" |
| No empieza sola con el Bluetooth | Revisa que tu dispositivo esté marcado y mira **Estado** y **Últimos intentos** en Ajustes > Bluetooth del coche |
| No se ve el velocímetro flotante | Permite mostrar sobre otras apps. Si Android lo bloquea, sigue [estos pasos](#si-android-no-te-deja-activar-mostrar-sobre-otras-apps) |

## Créditos y licencias de los datos

- **Radares Open Source:** [GeiserX/radares-anunciados-ha](https://github.com/GeiserX/radares-anunciados-ha) y sus fuentes, ODbL 1.0.
- **Radares BBS:** [laradiobbs.net](https://laradiobbs.net), gratuita y de libre distribución citando su origen, para uso personal y no comercial.
- **Tramos de Cataluña:** Servei Català de Trànsit (Generalitat de Catalunya). Puntos kilométricos: CartoCiudad, CC BY 4.0 scne.es.
- **Nombres de lugares:** [GeoNames](https://www.geonames.org), CC BY 4.0.
- **Mapa y trazados:** © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright), ODbL.

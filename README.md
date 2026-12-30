🚴 Velora
Analiza tus salidas en bicicleta, incluso si no tienes potenciómetro. Velora es una aplicación web en español que permite importar tu historial de Strava, explorar cada recorrido segundo a segundo y comparar tu rendimiento a lo largo del tiempo.

La edición local se distribuye en un único archivo HTML. Funciona sin servidor, sin cuenta y sin suscripción.

[Descargar Velora](./Velora.html) · Primeros pasos · Potencia estimada · Privacidad
Primeros pasos
1. Abre [Velora.html](./Velora.html) en GitHub y pulsa Download raw file para descargarlo. También puedes usar Code → Download ZIP y extraer el contenido del repositorio.
2. Guarda el HTML en una carpeta fija y ábrelo con Chrome o Microsoft Edge.
3. En Configuración, introduce tu peso y el del equipamiento. Si conoces tu FTP (potencia umbral funcional), añádelo para calcular las zonas de potencia y la carga de entrenamiento.
4. En Bicicletas, revisa el peso de tu bici, los neumáticos y la resistencia a la rodadura. Selecciona tu bicicleta habitual en el perfil.
5. En Importar, selecciona el ZIP original de Strava sin descomprimirlo. Mantén la pestaña abierta hasta que termine el proceso.
6. Revisa las actividades importadas, los duplicados y las incidencias. Abre una salida en Actividades para empezar a analizarla.
Los valores iniciales del perfil son orientativos. Si ya habías importado tus salidas, puedes usar Configuración → Recalcular historial. Esta operación sustituye los ajustes individuales por los perfiles correspondientes a cada fecha.

Funciones principales
Sección	Qué puedes hacer
Inicio	Consultar distancia, tiempo en movimiento, desnivel y progreso semanal.
Actividades	Filtrar por fecha, deporte, bicicleta, duración, distancia y desnivel.
Análisis	Revisar la evolución diaria, semanal, mensual y anual.
Potencia y velocidad	Explorar gráficos sincronizados, seleccionar intervalos y descargar los datos en CSV.
Comparar	Superponer hasta cinco salidas y comparar sus parciales por kilómetro.
Entrenamiento	Planificar sesiones, definir objetivos y consultar estimaciones de fitness, fatiga y frescura.
Rutas y segmentos	Importar y exportar GPX, explorar el mapa de calor personal y comparar intentos en un mismo tramo.
Bicicletas	Registrar componentes, kilometraje, revisiones y reparaciones.
Cómo analizar una subida
Abre una actividad con GPS y arrastra el cursor sobre el gráfico de altitud para seleccionar la subida. Velora actualiza las estadísticas del tramo y permite consultar la velocidad, la potencia y el pulso disponibles en cada segundo.

Si el tramo mide al menos 100 metros y tiene coordenadas válidas en ambos extremos, puedes guardarlo como segmento. En Segmentos encontrarás los intentos detectados en tu historial y podrás compararlos con tu mejor tiempo.
Formatos compatibles
Formato	Datos que puede leer Velora
ZIP de Strava	Archivos de actividad y tablas de metadatos reconocidas, incluidos archivos internos comprimidos con GZ.
FIT y TCX	Muestras del dispositivo, vueltas y sensores disponibles.
GPX	Coordenadas, altitud, marcas de tiempo y extensiones compatibles.
CSV y JSON	Resúmenes de actividades y series de muestras con campos reconocidos.
Los archivos disponibles determinan el nivel de detalle. Una actividad que solo contiene un resumen puede aparecer en el historial sin gráficos segundo a segundo. Un GPX sin marcas de tiempo puede utilizarse como ruta.
Potencia estimada
Cuando la salida no incluye un canal de potencia, Velora estima el esfuerzo a partir de la velocidad, la pendiente, la aceleración, la masa total, la resistencia aerodinámica, la rodadura y la eficiencia de la transmisión. También permite ajustar el viento y la temperatura.

Potencia registrada significa que los vatios estaban en el archivo. Su presencia por sí sola no confirma que procedan de un potenciómetro.

Potencia estimada significa que Velora ha calculado los vatios mediante un modelo físico. El GPS no permite conocer con certeza el rebufo, las frenadas ni cuándo se deja de pedalear. Por eso algunos intervalos quedan sin estimación.
- Resolución temporal. Se interpolan muestras separadas por un máximo de 30 segundos. Los huecos mayores se conservan sin rellenar.
- Potencia media. Se calcula con los segundos que tienen potencia válida.
- Potencia ponderada. Se calcula la media móvil de 30 segundos, se eleva cada ventana completa a la cuarta potencia y se obtiene la raíz cuarta del promedio.
- Cobertura. Indica qué porcentaje de la salida tiene potencia evaluable. Conviene revisarlo antes de comparar dos entrenamientos.
Los resultados pueden diferir de los de Strava u otras plataformas por el filtrado, las pausas, los parámetros físicos y los datos disponibles.
Privacidad
Las actividades y los archivos originales se almacenan cifrados en el navegador mediante IndexedDB. La clave local se guarda en el mismo perfil del navegador. Evita usar un equipo compartido para almacenar recorridos privados.

El análisis funciona localmente. El fondo cartográfico de OpenStreetMap es opcional y requiere conexión. Si lo activas, el proveedor recibe tu dirección IP y la zona visible del mapa.
Guarda una copia de seguridad. En Configuración → Descargar datos y originales puedes exportar tu historial. El ZIP descargado contiene datos personales y ubicaciones sin cifrar. Guárdalo en un lugar seguro y no lo subas a GitHub.

La edición local y la web alojada mantienen historiales separados. Antes de cambiar de navegador, mover el HTML o borrar los datos del sitio, exporta una copia. Para reconstruir el historial, extrae los archivos originales del respaldo y vuelve a importarlos. Los ajustes individuales y segmentos exportados en JSON no se restauran automáticamente.
Límites de la edición local
- El importador admite hasta 4 GiB por ZIP, 50.000 entradas, 64 MiB por archivo extraído y 8 GiB expandidos por lote. La capacidad efectiva depende del dispositivo y del almacenamiento disponible.
- La reconstrucción temporal admite actividades de hasta 72 horas.
- Las rutas dibujadas a mano unen los puntos en línea recta, sin navegación automática por carreteras.
- Para grabar con GPS, concede permiso de ubicación y mantén la pantalla encendida con la aplicación en primer plano.
- El asistente responde mediante reglas locales y consultas al historial. Esta edición no incluye funciones sociales ni seguimiento de emergencia en directo.

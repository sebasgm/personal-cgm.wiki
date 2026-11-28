# Funcionalidades principales

**Idioma:** [English](Features) · Español

Un cliente personal de monitoreo continuo de glucosa para Android, con su compañero en Wear OS
y una vista opcional desde el navegador. Lee del servicio de seguimiento en la nube del
fabricante del sensor y lo convierte en una pantalla, un despertador, un registro y un conjunto
de herramientas de tendencias — todo corriendo en tu propio dispositivo.

> ### No es consejo médico ni un producto médico
>
> Esta app muestra lecturas que no midió, por una interfaz que no controla. Puede llegar tarde,
> equivocarse o quedarse callada sin avisar, y sus alarmas pueden no llegar por razones que
> están fuera de su control.
>
> **No la uses para decidir una dosis ni para tratar una hipoglucemia.** La app oficial del
> fabricante y una punción digital son las fuentes que valen. Ningún organismo regulador la
> evaluó y no tiene ninguna garantía.

La lista completa, con el razonamiento detrás de cada decisión, está en
[FEATURES.md](https://github.com/sebasgm/personal-cgm/blob/main/FEATURES.md) (en inglés). Esta
página es lo destacado.

---

## La lectura actual

- El valor en grande, con el color de su zona, la flecha de tendencia y el cambio desde la
  lectura anterior.
- Una **antigüedad viva** que sube segundo a segundo, lleguen datos nuevos o no.
- **Si la lectura envejece, pierde el color.** Pasado un umbral el número se vuelve gris: un
  número verde de hace cuarenta minutos se lee como "todo bien" cuando la verdad es "no se
  sabe".
- El valor en la **barra de estado**, dibujado dentro del ícono de la notificación permanente.
  Una lectura vieja no se muestra ahí: va un signo de pregunta en su lugar, porque al lado de
  un ícono no hay espacio para decir "hace 17 minutos" y un número ahí se leería como ahora.
- **Los días del sensor** junto a las cifras de glucosa, en rojo sus últimos tres días y dicho
  con palabras el último. Tres días porque lo único que puede hacer quien lo usa es tener el
  próximo a mano, y esa decisión necesita un día o dos de anticipación.

## El gráfico

- Trazo de área completa sobre una banda clara de rango, con un punto por cada medición real.
- **La línea se corta en los huecos**, porque unirla a través de uno dibuja lecturas que nunca
  se tomaron.
- Pinzá para hacer zoom, de quince minutos a siete días; arrastrá para recorrer el historial,
  con flechas por día, selector de fecha y un control para volver a ahora.
- Un reloj abajo, en horas redondas. **La marca que cruza la medianoche lleva su fecha** en
  lugar de "00:00": si no, mirar tres días atrás se ve exactamente igual que esta mañana.
- **Los umbrales de alarma como líneas punteadas**: los niveles que realmente te van a
  despertar, no los límites de color de la pantalla.

## Alarmas

- **Cinco alarmas independientes** — bajo urgente, bajo, alto, muy alto y pérdida de señal —
  cada una con su umbral, su intervalo de repetición y su ajuste de No molestar.
- **Los umbrales son independientes del rango de pantalla.** Una alarma al borde del objetivo
  suena todo el tiempo, y una alarma que suena todo el tiempo se ignora.
- **Callada mientras te recuperás.** Un valor bajo que ya está subiendo suena una vez, queda
  visible y en silencio, y vuelve a sonar si la tendencia se estanca. El bajo urgente queda
  afuera de eso: recuperarse no es razón para dejar de avisar una hipoglucemia severa.
- **Los datos viejos solo disparan la alarma de pérdida de señal.** Alarmar por una lectura de
  hace media hora te despierta por un valor bajo que ya terminó.
- El estado de las alarmas sobrevive a un reinicio, así que un reinicio no puede volver a
  anunciar lo que ya escuchaste.

## Tendencias y patrones

- **GMI y A1C estimada**, dichas como lo que son —estimaciones hechas con datos del sensor, no
  valores de laboratorio— y además **dibujadas** contra la glucosa promedio: dos rectas que se
  cruzan cerca de 154 mg/dL, así se ve por qué discrepan con todo derecho.
- **Tiempo en rango** en cinco zonas, en ventanas que van de un día a 90.
- **El día dibujado dos veces** con los mismos percentiles: una **cinta** continua a lo largo
  de las 24 horas, que contesta *cuándo* empieza una subida y cuánto dura una meseta; y ocho
  **cajas de tres horas**, que contestan *cuánto*. Bandas en lugar de promedios: una hora que
  promedia 140 entre 60 y 260 y otra que promedia 140 entre 125 y 155 son días distintos que un
  gráfico de promedios dibuja igual.
- Tocá cualquiera de los dos gráficos para ver la mediana de ese tramo, el 50% central, la
  dispersión 10–90 **y sobre cuántos días se calculó**.
- **La insulina por día en barras apiladas**, basal abajo y bolo encima, así la altura de la
  barra es el total del día y la unión es el reparto. Un día que nadie anotó es un hueco, no
  una barra de altura cero: el cero afirma que no se aplicó insulina, el hueco solo dice que no
  se anotó nada.
- **"El sensor contra la tira"**: los resultados de punción digital emparejados con la lectura
  del sensor más cercana, con la diferencia promedio y las zonas de la grilla de error de
  Clarke, en palabras. Separados por lo que estaba haciendo la glucosa —bajando, estable,
  subiendo— porque eso es lo que distingue un sensor que lee *alto* de uno que lee *tarde*.
- **Cada estadística dice qué cobertura tiene**, y por debajo de un umbral de confiabilidad se
  muestra atenuada en lugar de presentarse con seguridad.

## Registro y Diario

Dos pantallas con nombres distintos a propósito. El **Registro** es lo que midió el sensor y no
se puede editar; el **Diario** es lo que hizo una persona y tiene que poder corregirse.

- **Registro de insulina**, basal y bolo, en un teclado numérico.
- **Cada dosis guarda la glucosa que tenías al aplicarla**, tomada de la lectura más cercana a
  la hora en que te la diste y copiada en la fila. Las lecturas se borran al año, así que el par
  solo sobrevive como copia. Si no hay ninguna lectura a menos de un cuarto de hora, no se
  guarda glucosa: nunca la más cercana a cualquier distancia.
- **Carbohidratos en gramos**, con chips para las cantidades que la gente estima de verdad.
  Solo gramos: sin base de datos de alimentos ni selector de porciones.
- Insulina y comida **intercaladas en un mismo historial**, porque un bolo y la comida que
  cubrió solo tienen sentido uno al lado del otro — y así es como se detecta la comida que te
  olvidaste de cubrir. Nunca se suman entre sí.
- **Resultados de punción digital**, dibujados en el gráfico como un rombo entre los puntos
  redondos del sensor, guardados en su propia tabla y nunca unidos a la serie de lecturas.
- **Lectura del medidor por Bluetooth**, con el servicio de glucosa estándar del Bluetooth SIG:
  todo el historial guardado en la primera lectura y después solo lo nuevo, midiendo el reloj
  del medidor contra el del teléfono. Los resultados nuevos llegan solos — sin sondeo, sin
  búsqueda en segundo plano y **sin permiso de ubicación**, porque la búsqueda es la mitad que
  lo necesita.
- **La tira mueve el número de Ahora** durante los minutos en que ella y una lectura del sensor
  describen el mismo momento — pero solo con el trazo estable, y **ninguna alarma juzga nunca la
  mezcla**: al motor de alarmas se le entrega la peor de las dos mediciones reales.

## Informes y exportaciones

- **Un informe sobre cualquier ventana, cortado en los tramos que elijas** — por día, semana,
  mes o en partes iguales — con distribución, promedio, mediana, tiempo en rango y cobertura de
  cada uno. Se exporta en CSV, JSON o HTML, y se imprime en PDF.
- **Una cifra cada pocas horas dentro de cada tramo**, con la resolución que elijas. El promedio
  de un tramo dice cómo fue la semana; seis cifras por día dicen *en qué momento* del día fue
  así.
- Promedio y mediana juntos, sin que uno reemplace al otro: la glucosa tiene mucho más espacio
  arriba del objetivo que abajo, así que los dos se separan cada vez que una racha va alta.
- **La cobertura, los umbrales y el aviso médico viajan dentro del archivo.** Un archivo se
  manda por mail, se imprime y se lee meses después, por alguien que no estuvo ahí.
- El informe está **traducido por completo**, el aviso médico incluido. Los encabezados del CSV
  y las claves del JSON quedan en inglés a propósito: un script los nombra tal cual.
- El Diario también se exporta, y cada dosis lleva su glucosa en una columna `glucose_mgdl`,
  siempre en mg/dL sea cual sea la unidad que muestre el teléfono.

## Proyección

- Un **pronóstico opcional**, punteado dentro de una banda de confianza y separado de los datos
  medidos por un divisor visible.
- **La banda está medida, no supuesta**: es la dispersión de los errores reales del modelo
  contra tu propio historial.
- **Dice su propia tasa de acierto**, medida sobre historial con el que la banda no se ajustó:
  puede decirte que su banda del 50% acertó el 48% de las veces.
- Hay que aceptarlo cada vez que se abre la app. **Nunca alimenta una alarma y nunca cuenta como
  lectura.** Viene apagado.

## Accesibilidad

- **Tres tipografías**: la del sistema, una de alta legibilidad y una específica para dislexia —
  cada una descrita por lo que muestra la evidencia, no por su fama.
- **Tamaño de texto, espaciado entre letras y entre líneas** como controles continuos, puestos
  *arriba* de la elección de tipografía porque importan más y ayudan a cualquier lector.
- **Tres paletas de zonas**: convencional, segura para daltonismo y de alto contraste. **El
  color nunca es la única señal**: las zonas también llevan posición, etiqueta y forma.
- Modo oscuro en todas las pantallas, porque esta es una app que se abre a las tres de la
  mañana.

## El reloj

- Una complicación de Wear OS y un puente por Data Layer, alimentados desde el teléfono.
- El reloj **toma el número de versión del teléfono**: se instalan como par, y una muñeca que
  informa una versión propia se desfasa del teléfono en silencio.

## De dónde salen las lecturas

- **De la nube de seguimiento del propio fabricante**, consultada cerca de una vez por minuto,
  **o de lo que ya esté leyendo otra app en el mismo teléfono**, recibido por un broadcast
  local.
- Esa segunda vía hace que la app soporte sensores de los que no sabe nada: hereda todos los
  que lea la otra app, y no necesita **ni cuenta, ni contraseña, ni red**.
- **La app dice lo que no puede saber.** No tiene manera de saber si el broadcast está siquiera
  activado en la otra app, así que nombra el ajuste y dice si llegó algo, en lugar de inventar
  un estado.

## Privacidad

- **Todo corre en tu dispositivo por defecto.** Sin cuenta, sin analítica, sin nada subido.
- Las credenciales se cifran con una clave guardada en el keystore por hardware; la contraseña
  solo viaja al fabricante del sensor.
- **El historial es tuyo y local**: la app acumula su propio registro con resolución de minutos,
  que es lo que hace posibles las vistas de largo plazo.
- Un **relay opcional**, apagado hasta que lo configures, que empuja la lectura actual a un
  servidor propio. El servidor guarda un solo valor en memoria, sin historial, y se olvida de
  todo al reiniciarse.

---

## Lo que deliberadamente no hace

Cada punto es una decisión, no una omisión.

- **No es un producto médico.** Describe lo que pasó; nunca sugiere qué hacer.
- **Las predicciones nunca disparan ni silencian una alarma.** La opinión de un modelo no puede
  callar una hipoglucemia medida.
- **Sin cuentas.** Iniciar sesión significa las credenciales del fabricante; un bloqueo de la
  app es un bloqueo en este dispositivo.
- **Sin compartir con cuidadores.** El servicio de arriba ya lo hace, y una alerta basada en el
  dispositivo fallaría justo cuando se la necesita: un teléfono muerto, sin conexión o dormido.
- **Ninguna promesa de que las alarmas lleguen.** El sistema operativo puede demorar o suprimir
  notificaciones, y decir lo contrario sería la afirmación más peligrosa de la app.

---

[Releases](https://github.com/sebasgm/personal-cgm/releases) ·
[CHANGELOG](https://github.com/sebasgm/personal-cgm/blob/main/CHANGELOG.md) ·
[FEATURES.md](https://github.com/sebasgm/personal-cgm/blob/main/FEATURES.md) ·
[README](https://github.com/sebasgm/personal-cgm/blob/main/README.md)

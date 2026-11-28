# Funcionalidades principales

**Idioma:** [English](Features) · Español

Un cliente personal de monitoreo continuo de glucosa para Android, con su compañero en Wear OS y
una vista opcional desde el navegador. Lee el servicio de seguimiento en la nube del fabricante
del sensor y lo convierte en una pantalla, un despertador, un registro y un conjunto de
herramientas de tendencias — todo en tu propio dispositivo.

> ### No es consejo médico ni un producto médico
>
> Muestra lecturas que no midió, por una interfaz que no controla, y puede llegar tarde,
> equivocarse o quedarse callada sin avisar. **No la uses para decidir una dosis ni para tratar
> una hipoglucemia.** La app oficial del fabricante y una punción digital son las fuentes que
> valen.

La lista completa, con el razonamiento detrás de cada decisión, está en
[FEATURES.md](https://github.com/sebasgm/personal-cgm/blob/main/FEATURES.md) (en inglés).

---

## La lectura actual

- El valor en grande con el color de su zona, la flecha de tendencia, el cambio desde la lectura
  anterior y una **antigüedad viva** que sube segundo a segundo, lleguen datos o no.
- **Si la lectura envejece, pierde el color.** Un número verde de hace cuarenta minutos se lee
  como "todo bien" cuando la verdad es "no se sabe".
- El valor en la **barra de estado**, que se oculta cuando envejece: al lado de un ícono no hay
  espacio para decir "hace 17 minutos" y un número ahí se leería como ahora.
- **Los días del sensor**, en rojo sus últimos tres — la anticipación que hace falta para tener
  el próximo a mano.

## El gráfico

- Trazo de área completa sobre una banda de rango, un punto por medición real, y **la línea se
  corta en los huecos** en vez de dibujar lecturas que nunca se tomaron.
- Pinzá para hacer zoom, de quince minutos a siete días; arrastrá para recorrer el historial, con
  flechas por día, selector de fecha y vuelta a ahora.
- **La marca que cruza la medianoche lleva su fecha**, así mirar tres días atrás nunca se ve
  igual que esta mañana.
- **Los umbrales de alarma como líneas punteadas**: los niveles que de verdad te van a despertar.

## Alarmas

- **Cinco alarmas independientes** — bajo urgente, bajo, alto, muy alto y pérdida de señal — cada
  una con su umbral, su repetición y su ajuste de No molestar.
- **Los umbrales son independientes del rango de pantalla.** Una alarma al borde del objetivo
  suena todo el tiempo, y una que suena todo el tiempo se ignora.
- **Callada mientras te recuperás**, salvo el bajo urgente: recuperarse no es razón para dejar de
  avisar una hipoglucemia severa.
- **Los datos viejos solo disparan la alarma de pérdida de señal**, nunca un valor bajo que ya
  terminó.
- El estado de las alarmas sobrevive a un reinicio.

## Tendencias y patrones

- **GMI y A1C estimada**, más un gráfico de las dos contra la glucosa promedio que muestra por
  qué discrepan con todo derecho.
- **Tiempo en rango** en cinco zonas, en ventanas de un día a 90.
- **El día dibujado dos veces** con los mismos percentiles: una cinta a lo largo de las 24 horas
  contesta *cuándo* empieza una subida, y ocho cajas de tres horas contestan *cuánto*. Bandas en
  lugar de promedios: 140 entre 60 y 260 y 140 entre 125 y 155 son días distintos.
- Tocá cualquiera de los dos para ver la mediana del tramo, el 50% central, la dispersión 10–90
  **y sobre cuántos días se calculó**.
- **La insulina por día en barras apiladas**, basal abajo y bolo encima. Un día que nadie anotó
  es un hueco, no un cero: el cero afirma que no se aplicó insulina.
- **"El sensor contra la tira"**: punciones digitales emparejadas con la lectura más cercana, con
  la diferencia promedio y las zonas de la grilla de Clarke — separadas por bajando, estable y
  subiendo, que es lo que distingue un sensor que lee *alto* de uno que lee *tarde*.
- **Cada estadística dice qué cobertura tiene**, y se muestra atenuada por debajo de un umbral de
  confiabilidad.

## Registro y Diario

El **Registro** es lo que midió el sensor y no se puede editar; el **Diario** es lo que hizo una
persona y tiene que poder corregirse.

- **Insulina**, basal y bolo — y **cada dosis guarda la glucosa que tenías al aplicarla**, copiada
  en la fila, porque las lecturas se borran al año.
- **Carbohidratos en gramos**, con chips para las cantidades que la gente estima de verdad. Sin
  base de datos de alimentos ni selector de porciones.
- Insulina y comida **intercaladas en un mismo historial** —así se detecta la comida que te
  olvidaste de cubrir— y nunca sumadas entre sí.
- **Punciones digitales** dibujadas como rombos entre los puntos del sensor, en su propia tabla y
  nunca unidas a la serie de lecturas.
- **El medidor por Bluetooth**, con el servicio de glucosa estándar: los resultados nuevos llegan
  solos, sin sondeo, sin búsqueda y **sin permiso de ubicación**.
- **La tira mueve el número de Ahora**, pero solo con el trazo estable — y **ninguna alarma juzga
  nunca la mezcla**: al motor se le entrega la peor de las dos mediciones reales.

## Informes y exportaciones

- **Cualquier ventana, cortada en los tramos que elijas** — día, semana, mes o partes iguales —
  con distribución, promedio, mediana, tiempo en rango y cobertura. CSV, JSON, HTML y PDF.
- **Una cifra cada pocas horas dentro de cada tramo**: el promedio dice cómo fue la semana, seis
  cifras por día dicen *en qué momento* del día fue así.
- **La cobertura, los umbrales y el aviso médico viajan dentro del archivo**, que alguien va a
  leer meses después sin haber estado ahí.
- Traducido por completo. Los encabezados del CSV y las claves del JSON quedan en inglés para que
  los scripts sigan funcionando.

## Proyección

- **Opcional**, punteada dentro de una banda de confianza **medida con los errores reales del
  modelo** contra tu historial, no supuesta.
- **Dice su propia tasa de acierto**: puede decirte que su banda del 50% acertó el 48% de las
  veces.
- **Nunca alimenta una alarma ni cuenta como lectura.** Viene apagada.

## Accesibilidad

- **Tres tipografías** — del sistema, de alta legibilidad y específica para dislexia — descritas
  por lo que muestra la evidencia, no por su fama.
- **Tamaño de texto y espaciado entre letras y líneas** como controles continuos, arriba de la
  elección de tipografía porque ayudan a cualquier lector.
- **Tres paletas de zonas**, con una segura para daltonismo y otra de alto contraste. **El color
  nunca es la única señal.**
- Modo oscuro en todas las pantallas, porque esta app se abre a las tres de la mañana.

## El reloj

Una complicación de Wear OS y un puente por Data Layer alimentados desde el teléfono, que toma su
número de versión para que el par no se desfase en silencio.

## De dónde salen las lecturas

- **De la nube del propio fabricante**, consultada cerca de una vez por minuto, **o de lo que ya
  esté leyendo otra app en el mismo teléfono**, por un broadcast local — esa vía no necesita ni
  cuenta, ni contraseña, ni red, y soporta sensores de los que la app no sabe nada.
- **La app dice lo que no puede saber** en lugar de inventar un estado.

## Privacidad

- **Todo corre en tu dispositivo por defecto.** Sin cuenta, sin analítica, sin nada subido.
- Las credenciales se cifran con una clave del keystore por hardware; la contraseña solo viaja al
  fabricante.
- **El historial es tuyo y local**, con resolución de minutos, que es lo que hace posibles las
  vistas de largo plazo.
- Un **relay opcional** a un servidor propio: un solo valor en memoria, sin historial, olvidado al
  reiniciarse.

---

## Lo que deliberadamente no hace

- **No es un producto médico.** Describe lo que pasó; nunca sugiere qué hacer.
- **Las predicciones nunca disparan ni silencian una alarma.**
- **Sin cuentas** y sin compartir con cuidadores: una alerta basada en el dispositivo fallaría
  justo cuando se la necesita, con un teléfono muerto, sin conexión o dormido.
- **Ninguna promesa de que las alarmas lleguen.** El sistema operativo puede demorarlas o
  suprimirlas, y decir lo contrario sería la afirmación más peligrosa de la app.

---

[Releases](https://github.com/sebasgm/personal-cgm/releases) ·
[CHANGELOG](https://github.com/sebasgm/personal-cgm/blob/main/CHANGELOG.md) ·
[FEATURES.md](https://github.com/sebasgm/personal-cgm/blob/main/FEATURES.md) ·
[README](https://github.com/sebasgm/personal-cgm/blob/main/README.md)

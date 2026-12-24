---
titulo: "En un telco: turnos, alarmas, metas y tu propio proyecto"
curso: "Ciencias del comportamiento: por qué hacemos lo que hacemos"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# En un telco: turnos, alarmas, metas y tu propio proyecto

*Dentro de la empresa también hay conductas: mirar una alarma, saltarse un paso, cortar una llamada, callar un error o abrir un correo falso. **Casi siempre el entorno explica más que el carácter.** El capítulo termina con un taller para que hagas tu propio plan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html.

Son las 3 de la madrugada en el **NOC** (*Network Operations Center*, centro de operaciones de red) de **Fibra Ejemplo**, un operador ficticio. **Daniela**, operadora del turno de noche (de 19:00 a 07:00), tiene la pantalla llena de alarmas. La mayoría no pide nada. Una sí.

Después se preguntará por qué no la vio. Esa pregunta tiene dos versiones. «¿Por qué no prestó atención?» busca un culpable. «¿Qué le mostraba la pantalla y qué le pedía el turno?» busca algo que se pueda arreglar. Este capítulo usa la segunda, con las herramientas del curso: la conducta, el obstáculo, la intervención, la medida y los límites éticos.

> **Imagínalo así.** Un detector de humo que suena cada vez que cocinas termina desconectado. No porque quien vive allí no quiera cuidarse, sino porque el aparato le enseñó que el ruido no significa nada. El día del incendio, está apagado.

## Demasiadas alarmas: cuando el turno de noche deja de verlas

Una **alarma** es un aviso de que algo requiere atención. Cuando la mayoría no requiere nada, la mente aprende a no responder: la consecuencia de mirarlas es casi siempre ninguna, como en la extinción del [capítulo 2](https://aaramirez.github.io/ciencias-del-comportamiento/02-antes-y-despues.html). En salud esto se llama **fatiga de alarmas** (*alarm fatigue*), y se ha estudiado sobre todo con los monitores de hospital. A eso se suman el cansancio y el sueño del turno de noche ([capítulo 3](https://aaramirez.github.io/ciencias-del-comportamiento/03-el-animal-y-el-cerebro.html)) y los límites de la atención ([capítulo 4](https://aaramirez.github.io/ciencias-del-comportamiento/04-atencion-y-memoria.html)).

*Diagrama: **El ciclo de la fatiga.** Muchas alarmas que no piden acción llevan a mirarlas menos; una importante se pierde; después se agregan más «por si acaso», y vuelve a empezar. Se rompe abajo: quitando las que no piden acción.* ([ver el diagrama](https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html#14-diagrama-1))

La respuesta natural a un incidente es agregar otra alarma. Suele empeorar el problema. Mejor es preguntar por cada tipo de alarma: **¿qué debe hacer la persona cuando aparece?** Si la respuesta es «nada», no debería pedirle atención. Sirven tres cosas:

- **Agrupar** en una sola las que vienen de la misma causa (un cable cortado genera cientos).
- **Ocultar o retrasar** las que se apagan solas en poco tiempo.
- **Revisar** cada mes las que más aparecen y nunca llevaron a una acción.

Ninguna es gratis: agrupar u ocultar puede tapar una alarma que sí pedía acción. Por eso se mira cada semana lo que quedó tapado.

El **relevo de turno** es otro momento frágil. Los quince minutos entre el turno de noche y el de día son el lugar donde una alarma «vista pero pendiente» se pierde. Ayuda una lista fija de relevo: qué está abierto, qué se prometió, qué está en observación y a quién llamar. Se lee entre dos, con tiempo en el horario y sin apurar a quien se va.

Cuidado con el atajo: subir el umbral para ver menos puede esconder una alarma importante que empieza pequeña, como una fibra que pierde señal de a poco. El tema técnico está en [alarmas](https://aaramirez.github.io/nms/06-alarmas.html), [correlación](https://aaramirez.github.io/nms/07-correlacion.html) y [el NOC](https://aaramirez.github.io/nms/12-el-noc.html).

> **Laboratorio interactivo: El turno de noche**
>
> Ajusta el filtro de alarmas de Daniela: qué severidad se muestra, si se agrupan y si se ocultan las que se apagan solas. Mira cuántas importantes se atienden, cuántas se pierden entre el ruido y cuántas quedan escondidas.
>
> Se usa en la página: https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html#14-lab-1

## La lista de verificación antes de un cambio en la red y antes de subir a un poste

Quien ha hecho algo cien veces confía en que no olvidará un paso. Justo por eso lo olvida. Una **lista de verificación** (*checklist*) saca la memoria de la cabeza: se vio en el [capítulo 4](https://aaramirez.github.io/ciencias-del-comportamiento/04-atencion-y-memoria.html).

*Diagrama: **Dos pausas.** A la izquierda, antes de un cambio en la red; a la derecha, antes de trabajar en un poste. Cada lista se detiene si algo falla: detenerse no es fracasar.* ([ver el diagrama](https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html#14-diagrama-2))

Qué aprender de la medicina, con sus dos caras:

- Un programa con una lista de 19 puntos en ocho hospitales se asoció con una baja de las muertes del 1,5 % al 0,8 % (Haynes y otros, 2009). Era una comparación de antes y después.
- Cuando se hizo obligatoria en 101 hospitales de Ontario, la mortalidad pasó de 0,71 % a 0,65 %, un cambio que no se pudo distinguir de la suerte (Urbach y otros, 2014).

La lectura práctica: **la hoja sola no trabaja**. Trabaja cuando el equipo la usa de verdad, detiene el trabajo si algo falla y la siente como suya. Una lista que se marca de memoria es papeleo.

Una buena lista:

1. Cabe en una pantalla y tiene de 5 a 9 puntos críticos.
2. Tiene un momento claro: antes de ejecutar, antes de subir.
3. Se lee en voz alta, idealmente entre dos.
4. Permite decir «no» sin costo: si detener un trabajo tiene un castigo, nadie lo detendrá.

En el poste, **Leonor**, supervisora de campo, puede preguntar qué impidió la última vez usar el equipo completo. ¿Estaba en la camioneta? ¿Faltaba tiempo en la agenda? La norma ya la conocen. El obstáculo es otro.

## La meta que se tuerce: llamadas cortas que no resuelven y ventas que se caen al mes

«Cuando una medida se vuelve una meta, deja de ser una buena medida». Es la formulación que se cita de la antropóloga Marilyn Strathern (1997), quien la tomó de Keith Hoskin, para la idea que hoy se conoce como **ley de Goodhart** (*Goodhart's law*), que viste en el [capítulo 9](https://aaramirez.github.io/ciencias-del-comportamiento/09-conducta-en-el-trabajo.html). La gente no tiene que ser deshonesta: responde a lo que se mide y se premia.

*Diagrama: **La meta que se tuerce.** Se premia la llamada corta, se cierra antes, el cliente vuelve a llamar, la cola crece y se pide cortar más. El ciclo se rompe mirando además si el problema quedó resuelto.* ([ver el diagrama](https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html#14-diagrama-3))

Dos ejemplos de Fibra Ejemplo, ficticios:

- **Llamadas.** Si la cola de atención premia solo la duración media, conocida como **AHT** (*Average Handle Time*, tiempo medio de gestión), la llamada se corta y el problema vuelve. Conviene mirarlo junto con la **resolución al primer contacto** (**FCR**, *First Contact Resolution*) y las rellamadas.
- **Ventas.** Si se premia solo vender, aparecen planes que no se necesitan y bajas al primer mes. **Ciro Bermúdez**, gerente comercial, puede pagar parte del premio cuando el cliente sigue activo y sin reclamo a los 90 días.

> **Laboratorio interactivo: La meta de la cola**
>
> Cambia cuánto pesa la solución frente a la rapidez. Mira cuánto duran las llamadas, cuántas se resuelven a la primera, cuántas rellamadas aparecen y cuántas horas de agentes cuesta todo.
>
> Se usa en la página: https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html#14-lab-2

El mismo patrón aparece en otros lugares. Un equipo de campo al que se premia por órdenes cerradas puede cerrar antes de probar el servicio. Un equipo de red al que se castiga por cada cambio fallido puede dejar de hacer cambios necesarios. En los dos casos la gente hace exactamente lo que el número le pide. La pregunta útil no es «¿por qué hacen trampa?», sino «¿qué les estamos pidiendo sin decirlo?».

Un indicador que mira una sola cara casi siempre se puede cumplir sin lograr lo que se quería. Acompaña cada meta con otra que la cuide y pregunta cada trimestre qué está haciendo la gente para cumplirla. Más en [los errores clásicos de indicadores](https://aaramirez.github.io/definicion-de-indicadores/11-errores-clasicos.html).

## Contar el error a tiempo: la revisión sin culpables después de un incidente

Un cambio deja sin servicio a un grupo de clientes. Si la primera pregunta es «¿quién fue?», la próxima persona que vea algo raro dudará antes de decirlo. Si es «¿qué hizo posible esto?», llegan los detalles.

La **revisión sin culpables** (*blameless postmortem*) parte de que cada persona actuó con la información y las herramientas que tenía. Busca las causas sin señalar a nadie y termina en cambios concretos. No es «todo vale»: la imprudencia deliberada se trata aparte. La **seguridad psicológica** (*psychological safety*), la confianza de poder hablar sin ser castigado, se trata a fondo en [«Equipos de alto desempeño»](https://aaramirez.github.io/equipos-de-alto-desempeno/12-que-hace-rendir-a-un-equipo.html).

**Beatriz**, jefa de turno del NOC, puede abrir la reunión del viernes con estas preguntas:

1. ¿Qué pasó, con horas?
2. ¿Qué se veía en la pantalla en ese momento?
3. ¿Qué hizo que la decisión pareciera razonable?
4. ¿Qué habría permitido detectarlo antes?
5. ¿Qué cambiamos, quién y para cuándo?

El sesgo retrospectivo (*hindsight bias*) del [capítulo 5](https://aaramirez.github.io/ciencias-del-comportamiento/05-decisiones-y-atajos.html) hace que, sabiendo el final, todo parezca evidente. La pregunta 3 lo frena.

## El correo falso y la llamada falsa: autoridad, urgencia y cómo practicar la pausa

El **fraude por engaño** (*phishing* cuando es por correo) no rompe la técnica: pide a una persona que la abra. Usa autoridad («soy de sistemas»), **urgencia** («en 10 minutos se bloquea») y, a veces, premio o miedo. La autoridad y la escasez son del [capítulo 7](https://aaramirez.github.io/ciencias-del-comportamiento/07-influencia-social.html).

Un ejemplo ficticio, con las señales a la vista:

```
De: soporte@avisos.ejemplo.com
Asunto: URGENTE: clave vence
Gerencia pide que confirme
su clave antes de las 17:00
o perderá el acceso.
```

Señales: un dominio que no es el de la empresa, la urgencia, una autoridad que no se puede comprobar y una petición de clave. Ningún área legítima pide la clave por correo.

*Diagrama: **La pausa.** De arriba hacia abajo: llega algo urgente, se para, se verifica por otro canal y se reporta. Reportar protege a los demás, incluso si uno ya hizo clic.* ([ver el diagrama](https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html#14-diagrama-4))

Cómo practicarla:

- **Una regla fácil de recordar**: si pide dinero, claves o códigos y además apura, se verifica por otro canal.
- **Un número o un contacto que tú buscas**, no el que trae el mensaje.
- **Un botón de reportar** a un clic. En un experimento de 15 meses con más de 14.000 empleados de una empresa, reportar en grupo sirvió para detectar campañas rápido; y la formación que aparece al caer en un correo simulado **no** hizo a la gente más resistente, incluso pudo aumentar la susceptibilidad (Lain y otros, 2021). Las advertencias en los correos sí ayudaron.
- **Ningún castigo por reportar un clic propio**. Quien teme contarlo, lo esconde y da tiempo al atacante.

Más en [phishing e ingeniería social](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html).

## Que ventas, atención y red cooperen: metas compartidas

Ventas quiere vender, atención quiere cerrar llamadas y red quiere que no haya cambios un viernes. Cada meta tiene sentido; juntas pueden chocar. Ventas promete una instalación que red no puede cumplir, y atención recibe la queja.

Una **meta compartida** pide algo que ningún área logra sola. Por ejemplo, «clientes nuevos activos a los 90 días y sin una avería repetida». Para que funcione:

- Un solo número que miren las tres áreas, además de los propios.
- Datos comunes: la misma fuente de verdad sobre pedidos y fallas.
- Reuniones cortas donde se ve el mismo tablero y se decide una acción.
- Reconocimiento a quien ayuda a otra área.

Un ejemplo ficticio. Ciro, **Mónica** (supervisora de la cola) y **Beatriz** miran cada lunes las ventas que no llegaron a activarse y las que llamaron en la primera semana. No buscan quién falló: buscan en qué paso se rompió. Si la venta prometió una velocidad que la casa no puede recibir, la solución está en la venta, no en la cola. Si el equipo se instaló en un rincón sin señal, está en la instalación.

El favoritismo de grupo se vio en el [capítulo 5](https://aaramirez.github.io/ciencias-del-comportamiento/05-decisiones-y-atajos.html), y el «nosotros y ellos», en el [capítulo 8](https://aaramirez.github.io/ciencias-del-comportamiento/08-cultura-y-grupos.html). Las metas compartidas ayudan a ver a la otra área como parte del mismo nosotros. No lo arreglan solas: si los premios individuales siguen apuntando a otro lado, ganan los premios.

## Un sistema nuevo que nadie usa: diagnóstico con COM-B

Fibra Ejemplo estrena una aplicación para que el equipo de campo cierre las órdenes. Tres semanas después, muchos siguen anotando en papel. La reacción habitual es enviar otro correo recordando que es obligatorio.

Antes, usa **COM-B** (capacidad, oportunidad y motivación para una conducta, *Capability, Opportunity, Motivation, Behaviour*) del [capítulo 10](https://aaramirez.github.io/ciencias-del-comportamiento/10-disenar-el-cambio.html):

| Obstáculo | Cómo se ve | Qué probar |
|---|---|---|
| Capacidad | No sabe dónde está la función o la pantalla es confusa | Guía de una pantalla, practicar con una orden de prueba |
| Oportunidad | Sin señal en el lugar, el teléfono se apaga, toma más tiempo | Modo sin conexión, menos campos, tiempo en la agenda |
| Motivación | No le ve sentido o siente que lo vigila | Explicar para qué sirven los datos y devolverle algo útil |

La observación cuesta una mañana: acompaña a una cuadrilla, con su permiso, y mira dónde se traba. Lo que la gente dice y lo que hace pueden ser cosas distintas ([capítulo 8](https://aaramirez.github.io/ciencias-del-comportamiento/08-cultura-y-grupos.html)). La resistencia suele defender algo: tiempo, autonomía o el derecho a no parecer torpe. El cambio de una organización con herramientas nuevas está en [personas y cambio](https://aaramirez.github.io/adopcion-de-ia/10-personas-y-cambio.html).

> **En la práctica.** Cuando algo «no se cumple», escribe primero una frase observable («tres de cada diez órdenes se cierran en papel»), no una sobre las personas («no quieren usar la app»). La primera frase invita a mirar el camino. La segunda invita a regañar.

## Taller final: de una conducta de tu área a una prueba en pequeño

Es el momento de juntarlo todo. Elige una conducta de tu área que puedas observar y sobre la que tengas algo de influencia.

*Diagrama: **El taller en siete pasos.** De arriba hacia abajo, los seis campos de la hoja de diseño y la prueba en pequeño. La flecha punteada devuelve a la conducta con lo aprendido.* ([ver el diagrama](https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html#14-diagrama-5))

Un ejemplo de conducta bien elegida: «en el turno de noche, los cambios se anotan en el registro antes de ejecutarlos». Uno mal elegido: «mejorar la comunicación». El primero se puede ver y contar; el segundo no dice qué haría alguien distinto mañana.

Antes de escribir, tres reglas:

- **Nada de datos de personas**: describe conductas y situaciones, no nombres.
- **Pequeño**: un equipo, dos semanas, un cambio.
- **Transparente**: quien participa sabe que se está probando algo y por qué.

> **Laboratorio interactivo: El taller**
>
> Llena paso a paso conducta, obstáculo, intervención, medida, efecto no buscado y prueba ética. La lectura te avisa si la conducta no se puede observar o falta con qué comparar. Al final descarga tu plan como archivo de texto.
>
> Se usa en la página: https://aaramirez.github.io/ciencias-del-comportamiento/14-telco-equipos.html#14-lab-3

Para probar, usa la idea del [capítulo 11](https://aaramirez.github.io/ciencias-del-comportamiento/11-probar-y-cuidar.html): compara con un grupo que sigue igual, repartido al azar si se puede, y decide antes cuánto cambio contaría como éxito. Con pocas personas, una diferencia puede ser suerte: mira la dirección durante varias semanas y pregunta.

### Práctica (en el navegador): Presentar el plan a un colega y ajustarlo con sus preguntas

1. Descarga o copia el plan del taller.
2. Pide 15 minutos a un colega de otra área. Entrégale el plan sin explicarlo.
3. Pídele que responda: ¿qué conducta entendiste?, ¿qué obstáculo ves tú?, ¿qué podría salir mal?, ¿cómo sabrías que funcionó?
4. Anota sus preguntas sin defender el plan.
5. Cambia al menos una cosa y escribe por qué. Si la conducta involucra a otras personas, cuéntales la prueba antes de hacerla.

**Qué observar:** si el colega entiende otra conducta que la tuya, la frase no es observable. Sus preguntas suelen apuntar al obstáculo que diste por obvio y a un efecto no buscado que no habías visto.

## La herramienta de una hoja

La **hoja de diseño**, con un ejemplo inventado para el NOC:

| Campo | Ejemplo: las alarmas del turno de noche |
|---|---|
| **Conducta** (de la ficha) | La operadora atiende en menos de 10 minutos las alarmas que piden acción |
| **Obstáculo** (capacidad, oportunidad o motivación) | Oportunidad: la pantalla mezcla las que piden acción con cientos que no |
| **Intervención** | Agrupar por causa y ocultar las que se apagan solas en 2 minutos |
| **Medida** (con qué se compara) | Tiempo hasta atender las importantes, contra las cuatro semanas anteriores y, si se puede, contra otro turno que aún no cambió |
| **Efecto no buscado que se vigila** | Alguna alarma importante oculta por el filtro; se revisa cada semana |
| **Prueba ética** (¿podría explicárselo a la persona sin vergüenza?) | Sí: se explica qué se oculta, por qué y cómo recuperarlo |

### Pruébate

- **¿Por qué agregar más alarmas después de un incidente puede empeorar las cosas?**
  Respuesta: Porque aumenta el ruido y enseña a mirar menos. Conviene quitar las que no piden acción y agrupar por causa.
- **¿Qué mostraron las dos investigaciones sobre la lista de verificación en cirugía?**
  Respuesta: Que un programa de lista se asoció con menos muertes en ocho hospitales, pero la adopción obligatoria en Ontario no mostró un cambio claro. La hoja sola no basta.
- **¿Qué acompañarías a una meta de duración de llamada?**
  Respuesta: La resolución al primer contacto y las rellamadas, para que la rapidez no se logre cortando sin resolver.
- **¿Qué se hace ante un mensaje que pide una clave con urgencia?**
  Respuesta: Parar, verificar por otro canal que uno mismo busca y reportar, incluso si ya se hizo clic.
- **¿Qué distingue una revisión sin culpables?**
  Respuesta: Pregunta qué hizo posible el error y qué se veía en ese momento, y termina en cambios concretos en vez de señalar a una persona.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **matriz de severidad** de un NOC y quién decide qué es crítico?
   Pista: busca «alarm severity levels X.733».
2. ¿Qué encontró la investigación sobre turnos de 12 horas y errores de madrugada?
   Pista: busca «12 hour shifts night errors review».
3. ¿Qué dice la norma de tu país sobre seguridad en trabajos en altura y cerca de líneas eléctricas?
   Pista: busca la autoridad de salud y seguridad en el trabajo de tu país.
4. ¿Qué es una «cultura justa» y cómo separa el error honesto de la conducta imprudente?
   Pista: busca «just culture».

### Para saber más

- [Fatiga de alarmas](https://en.wikipedia.org/wiki/Alarm_fatigue) · Wikipedia, con la investigación en hospitales
- [Lista de verificación quirúrgica](https://www.who.int/teams/integrated-health-services/patient-safety/research/safe-surgery) · el programa de la Organización Mundial de la Salud (en inglés)
- [La lista quirúrgica en ocho hospitales](https://doi.org/10.1056/NEJMsa0810119) · Haynes y otros (2009)
- [Las listas quirúrgicas en Ontario](https://doi.org/10.1056/NEJMsa1308261) · Urbach y otros (2014)
- [Ley de Goodhart](https://en.wikipedia.org/wiki/Goodhart%27s_law) · Wikipedia, con la formulación de Strathern
- [Blameless postmortem culture](https://sre.google/sre-book/postmortem-culture/) · el libro de ingeniería de confiabilidad de Google
- [Phishing in organizations](https://arxiv.org/abs/2112.07498) · Lain y otros (2021), estudio de 15 meses

## Lo que te llevas

**Los equipos también responden a su entorno: arregla la alarma, la meta o la pantalla antes de pedir más cuidado.**

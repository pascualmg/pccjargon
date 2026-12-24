# PccJargon, el diccionario prohibido

La jerga que se habla en las oficinas de programadores y que la RAE no va a aceptar nunca. Mitad inglés,
mitad castellano, cien por cien verdad. Cada palabra tiene su enlace directo: pásaselo a quien no te entienda.

| Palabra | En cristiano | Peligro |
|---|---|:---:|
| [**autonix**](#autonix) | Tú mandas, las IA curran y todo queda escrito | 🟢 |
| [**autonixificar**](#autonixificar) | Enseñar a obedecer a un proyecto que solo hacía caso a uno | 🔥 |
| [**deployar**](#deployar) | Soltar tu código donde lo usa gente de verdad | 🔥🔥🔥 |
| [**floodear**](#floodear) | Ocho mensajes seguidos cuando bastaba uno | 🔥 |
| [**fuego**](#fuego) | Producción arde y catorce personas miran cómo teclea una | 🔥🔥🔥 |
| [**harcodear**](#harcodear) | Escribir a fuego un dato que mañana cambia | 🔥🔥 |
| [**harness**](#harness) | La jaula donde la IA hace el cabra sin matarse | 🟢 |
| [**hotfix**](#hotfix) | Apagar el fuego en pijama y con un cubo que igual es gasolina | 🔥🔥🔥 |
| [**passear**](#passear) | Llevar un dato de mano en mano hasta quien lo usa | 🔥 |
| [**programear**](#programear) | Programar como te sale de ahí mismo | 🔥🔥🔥 |
| [**pushear**](#pushear) | Mandar tu código a los demás y salir corriendo | 🔥🔥 |
| [**refactorear**](#refactorear) | Mover los muebles de una casa que se cae | 🔥🔥 |
| [**remotear**](#remotear) | Trabajar desde casa, lavadora incluida | 🟢 |
| [**tasktree**](#tasktree) | La lista de la compra, con ramas y con mirada | 🔥 |
| [**this is fine**](#this-is-fine) | Tomarse el café con la casa ardiendo | 🔥🔥🔥 |

<sub>🟢 inofensivo · 🔥 molesta · 🔥🔥 alguien se queda hasta tarde · 🔥🔥🔥 llama a tu madre</sub>

## autonix
Dícese del reglamento de convivencia entre una persona y su cuadrilla de inteligencias artificiales: tú decides, ellas curran, y ninguna da nada por bueno porque «a mí me va». Una dice qué hay que hacer, otra lo hace, otra lo intenta romper con toda su mala leche, y todo queda escrito para cuando mañana no se acuerde nadie, tú el primero. Si el [harness](#harness) es la jaula, autonix es la jaula, el domador y el manual del circo. El nombre junta *auto* (se hace solo) y *Nix* (la herramienta que consigue que funcione igual en tu ordenador que en el mío), y suena a jarabe para la tos.

**Ejemplos:**
- «¿Lo has hecho tú?» «Lo ha hecho autonix. Yo he decidido, que cansa más.»
- «Funciona.» «¿Lo has roto a propósito para ver si salta el test?» «...» «Pues no funciona.»
- «Es como tener becarios que no duermen, no comen y encima te corrigen a ti.»

```bash
nix run .#dev    # se levanta todo solo
nix run .#test   # ¿funciona o solo lo parece?
# desplegar a producción sin querer: no se puede, y ahí está la gracia
```

**Ver también:** [harness](#harness) · [programear](#programear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## autonixificar
Dícese de coger un proyecto que solo arranca en el ordenador de uno, los martes y si está de buenas, y dejarlo arrancando en cualquiera con un solo comando. No se tira nada y no se reescribe todo: se envuelve al bicho, se le ponen correa, cartilla y [harness](#harness), y se le enseña a obedecer las mismas órdenes que a los demás. Es como meter a tu cuñado en vereda, pero posible. Efecto secundario conocido: el que autonixifica uno ya no puede parar, y acaba mirando la tostadora con ojitos.

**Ejemplos:**
- «¿Cómo se arranca esto?» «Pregúntale a uno que se fue en 2019.» «Vale, lo autonixifico.»
- «Solo iba a cambiar el color de un botón.» «¿Y?» «He autonixificado el proyecto entero.»
- «Cariño, he autonixificado la lista de la compra.» «¿Y la leche?» «La leche no, pero la lista arranca en cualquier nevera.»

```bash
# antes de autonixificar
cat LEEME_ESTE_SI_v3_final.txt   # 47 pasos; el 12 es «reza»

# después de autonixificar
nix run .#dev                    # ya está. sospechoso, pero ya está
```

**Ver también:** [autonix](#autonix) · [harness](#harness) · [refactorear](#refactorear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## deployar
Llevar tu código de tu ordenador, donde funcionaba perfectamente, a producción, donde lo usan clientes de verdad y deja de funcionar al instante. Del inglés *deploy*, desplegar, como un paracaídas: si se abre, eres un héroe; si no, la caída la ve toda la empresa. Va acompañado de un ritual: refrescar los logs sin parpadear, aguantar la respiración y prometer a los dioses que nunca más deployarás un viernes.

**Ejemplos:**
- «Deployo y me voy a comer.» (no come: se pasa la tarde arreglando lo que ha deployado)
- «En mi máquina funciona.» «Pues deployamos tu máquina.»
- «¿Quién ha deployado?» es la frase más temida de cualquier oficina, sobre todo un viernes a las seis.

```bash
git push && deploy prod     # deployar
tail -f /var/log/errores    # lo que haces los siguientes 40 minutos
deploy rollback             # deployar marcha atrás, con cara de que no ha pasado nada
```

**Ver también:** [pushear](#pushear) · [programear](#programear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## floodear
Dícese de inundar un chat con mensajes seguidos, uno detrás de otro, sin dejar meter baza al de enfrente. Viene del inglés *flood* (inundación). El floodeador no escribe un párrafo: escribe ocho mensajes de una línea, y el móvil de la víctima vibra como una lavadora centrifugando. Suele acabar con la disculpa ritual: «ya paro de floodearte», que nunca es verdad.

**Ejemplos:**
- «Perdona, te estoy floodeando, pero es que mira esto… y esto… y esto otro.»
- «Silencia el grupo, que el cuñado está floodeando memes desde las siete de la mañana.»
- Versión programador: un bucle sin freno mandando avisos al canal del equipo.

```bash
while true; do enviar-mensaje "¿has visto mi último commit?"; done   # floodeo industrial
```

**Ver también:** [programear](#programear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---
## fuego
Dícese de cuando algo se rompe en producción y arde el chat, el teléfono y el culo de alguien, normalmente el del que menos culpa tiene. Todo fuego empieza igual, con un «¿a alguien más le va lento?», y pasa por las mismas fases: «a mí me funciona», «será la caché», «¿quién ha tocado algo?», silencio, y un jefe que entra en la llamada con la cámara puesta. Enseguida hay catorce personas mirando cómo teclea una, que es la forma que tiene la empresa de echar agua. Se apaga con un [hotfix](#hotfix), que con un poco de suerte es agua y con un poco menos es gasolina.

![Una oficina en llamas; en la pantalla pone: todo va bien](img/todo-va-bien.svg)

**Ejemplos:**
- «¿Es un fuego o es urgente?» «Es urgente.» «Entonces mañana.»
- «Yo no he tocado nada.» (ha tocado algo)
- «Tranquilos, está controlado.» (huele a pollo)
- «¿Desde cuándo está ardiendo?» «Desde el viernes, pero hasta hoy no se había quejado nadie.»

```bash
tail -f produccion.log   # la chimenea
git blame                # buscar al del mechero
git blame                # mierda, soy yo
```

**Ver también:** [hotfix](#hotfix) · [this is fine](#this-is-fine) · [deployar](#deployar)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## harcodear
Acción de settear el valor de una variable, objeto o función con un valor literal, escrito a fuego en el código, en vez de sacarlo de una constante o de la configuración como deberías. Funciona perfectamente hasta el día que ese valor cambia y hay que buscarlo en cuarenta ficheros, a las tres de la mañana, con producción caída. Del inglés *hardcode*: código duro, como la cabeza del que lo escribió.

**Ejemplos:**
- «¿Por qué en producción manda los correos a pruebas@ejemplo.com?» «Ah, eso lo harcodeé para probar.»
- «No lo harcodees, que luego nos acordamos todos de tu madre.»

```javascript
const iva = 0.21          // harcodeado: el día que cambie el IVA, a buscarlo
const precio = base * 1.21 // harcodeado y además repetido: nivel experto
```

**Ver también:** [programear](#programear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## harness
Dícese del arnés (que es lo que significa en inglés) que le pones al código, o a la inteligencia artificial que lo escribe, para que haga el cabra sin matarse. Es un sitio cerrado con todo de mentira: datos falsos, clientes falsos y dinero falso, donde se puede romper lo que haga falta y saber al momento si algo se ha roto. Como el arnés de escalar: no te hace subir mejor, pero cuando te caes se queda en anécdota. Sin harness también se puede, claro; se llama «probar en producción» y se hace una sola vez. [autonix](#autonix), por ejemplo, es un harness con normas, con jefe y con muy mala leche.

**Ejemplos:**
- «¿Y si la IA lo borra todo?» «Que lo borre, está en el harness.»
- «En mi ordenador funciona.» «Ya, pero ¿y en el harness?» (silencio)
- «Le he puesto un harness a la IA y ahora se equivoca igual, pero me entero yo antes que el cliente.»

```bash
rm -rf clientes/   # en el harness: jajaja, otra vez
rm -rf clientes/   # fuera del harness: actualizar el currículum
```

**Ver también:** [autonix](#autonix) · [harcodear](#harcodear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## hotfix
Dícese del arreglo que se hace corriendo, sudando y con producción en llamas (del inglés *hot*, caliente, y *fix*, arreglo: un apaño que quema). Es como se apaga un [fuego](#fuego): entras en pijama, con un cubo, a oscuras, y sales diciendo que estaba todo pensado. La norma dice que se toca una sola línea y se sale sin mirar atrás; la tradición, que esa línea lleva encima un comentario de «TEMPORAL, quitar mañana» que hoy cumple seis años. Un buen hotfix no se nota. Uno malo se arregla con otro hotfix, y a eso los expertos lo llaman «jueves».

**Ejemplos:**
- «Es un hotfix, una línea de nada.» (trae cuarenta ficheros)
- «¿Lo has probado?» «Es un hotfix.» «Ya, pero ¿lo has probado?» «Es un HOTFIX.»
- «Hotfix del hotfix del hotfix, ahora sí.» (ahora no)

```javascript
// TEMPORAL, quitar mañana (2019)
if (cliente === "el que grita") {
  return true
}
```

**Ver también:** [fuego](#fuego) · [harcodear](#harcodear) · [pushear](#pushear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## passear
Dícese del método utilizado para llevarse una variable o función desde un scope superior a uno inferior pasándola como parámetro en las subsecuentes llamadas de forma anidada. La variable va de función en función como el paquete de una mensajería: nadie la usa, todos la reenvían, y solo la abre el último de la fila.

**Ejemplos:**
- «Esta función recibe doce parámetros y solo usa uno; los otros once los passea.»
- «Deja de passear el usuario por toda la aplicación, que parece un mochilero.»

```javascript
var foo
function A(param) { B(param) }
function B(param) { C(param) }
function C(param) { console.log(param) } // por fin alguien lo usa

A(foo) // passea el parámetro foo
```

**Ver también:** [programear](#programear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## programear
Casi sinónimo de programar, con la sutil diferencia de hacerlo como te salga de la picha (de ahí lo de mear). Independientemente del objetivo final de la tarea a llevar a cabo y de las normas impuestas. El código programeado funciona, nadie sabe por qué, y nadie se atreve a tocarlo.

**Ejemplos:**
- «Esto no lo ha programado nadie: esto está programeado.»
- «Tenía prisa y lo programeé; ya lo refactorizo» (spoiler: nunca).

```javascript
if (usuario == "admin" || usuario == "Admin" || usuario == "ADMIN " || true) {
  // por si acaso
}
```

**Ver también:** [harcodear](#harcodear) · [pushear](#pushear) · [remotear](#remotear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## pushear
Subir tus cambios al repositorio compartido para que el resto del equipo los disfrute (o los sufra). Del inglés *push*, empujar, que es justo lo que haces: empujar tu código hacia los demás y huir. Su variante más temida es pushear un viernes a las seis de la tarde, y la más letal, pushear con fuerza (*force push*), que borra el trabajo de tus compañeros como quien pisa un castillo de arena.

**Ejemplos:**
- «Ya está pusheado, que me voy de vacaciones.»
- «¿Quién ha pusheado a main sin pasar los tests?» (silencio en la oficina)

```bash
git push              # pushear
git push --force      # pushear y que Dios reparta suerte
```

**Ver también:** [programear](#programear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## refactorear
Dícese de cambiar el código por dentro sin que cambie lo que hace por fuera, o eso juras tú (del inglés *refactor*, *refactoring*; los finos dicen «refactorizar»). Es el arte de mover los muebles de sitio en una casa que se cae: queda más bonita y se cae igual. Se promete siempre y se hace nunca, salvo un viernes por la tarde, sin tests, y tocando 47 ficheros «porque ya que estaba».

**Ejemplos:**
- «No es un bug, es que estoy refactoreando.»
- «Ya lo refactoreo en el siguiente sprint.» (el siguiente sprint lleva tres años sin llegar)
- «Solo iba a cambiar el nombre de una variable y he refactoreado medio proyecto.»

```javascript
// antes: funciona, nadie sabe por qué
function calcula(x) { return x * 2 + 0 }

// después de refactorear: tampoco
const CalculadoraFactoryStrategy = new AbstractDoblador().build().calcula
```

**Ver también:** [programear](#programear) · [pushear](#pushear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

## remotear
Trabajar desde fuera de la oficina con permiso de la empresa: conectarte a la VPN desde casa, desde el pueblo o desde la terraza de un bar, y que a efectos legales cuente como si estuvieras en tu silla. Cuando te dejan remotear, has triunfado en la vida. El remoteador profesional tiene la cámara apuntando a una estantería con libros que no ha leído, el micro en silencio y, fuera de plano, una lavadora centrifugando, la lumbre encendida y un plato de lentejas en el fuego.

**Ejemplos:**
- «Mañana remoteo, que viene el técnico de la caldera.» (spoiler: no viene ningún técnico)
- «¿Estás en la daily?» «Sí, sí, remoteando.» (está tendiendo la ropa con el móvil en el bolsillo)
- «Remotear es ganar: entre commit y commit he puesto tres lavadoras.»

```bash
vpn up && git pull   # remoteando
echo "lavadora 2/3"  # productividad real
```

**Ver también:** [pushear](#pushear) · [floodear](#floodear)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---


## tasktree
Dícese de la lista de la compra con estudios: le salen ramas, cada una tiene dueño y siempre hay una que pone «te toca» y te mira fijamente. Del inglés *task* (tarea) y *tree* (árbol), o sea, algo que en cristiano suena a que hay que regarlo. Las tareas van unas dentro de otras, la de arriba va antes que la de abajo y, como se ve entero de un vistazo, se acabó lo de «uy, no me acordaba».

**Ejemplos:**
- «¿En qué andas?» «Míralo en el tasktree, que yo ya no me acuerdo.»
- «Esto es urgentísimo.» «Pues súbelo en el tasktree y baja otra cosa.» «Bueno, tampoco tanto.»
- «Llevo todo el día sin hacer nada.» «Pone que has cerrado diecisiete.»

```org
* Navidad
** DONE Bajar el árbol del trastero
** NEXT Desenredar las luces
** TOCA ¿Estrella o ángel en la punta?
```

**Ver también:** [autonix](#autonix) · [this is fine](#this-is-fine)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---


## this is fine
Dícese de sentarse a tomar café mientras se quema la casa y decir que todo va bien (del inglés, «esto va bien», que es justo lo que no va). Es el estado natural del programador: el servidor arde, el móvil no para de sonar, hay catorce personas en la llamada y él da otro sorbito. No es valentía ni es inconsciencia, es que ya ha visto más [fuegos](#fuego) y sabe que el café frío no lo arregla ningún [hotfix](#hotfix).

[![Un perro con sombrero toma café en una habitación en llamas y dice: This is fine](https://media.giphy.com/media/QMHoU66sBXqqLqYvGO/giphy.gif)](https://giphy.com/gifs/this-is-fine-QMHoU66sBXqqLqYvGO)

<sub>El perro es de **[KC Green](https://kcgreendotcom.com)**, de la tira [«On Fire»](https://gunshowcomic.com/648) de su webcómic [Gunshow](https://gunshowcomic.com) (2013). El GIF son solo las dos primeras viñetas: **[aquí están las seis](https://gunshowcomic.com/648)**, y el perro no acaba bien. La animación es de Adult Swim, vía GIPHY.</sub>

**Ejemplos:**
- «¿Qué tal va el despliegue?» «This is fine.» (sale humo)
- «Hay 4.000 errores por minuto.» «Ayer había 5.000. Vamos mejorando.»
- «¿Te has quemado?» «Solo por dentro.»

```bash
./desplegar.sh || echo "this is fine"
```

**Ver también:** [fuego](#fuego) · [hotfix](#hotfix) · [deployar](#deployar)

[⬆ volver al índice](#pccjargon-el-diccionario-prohibido)

---

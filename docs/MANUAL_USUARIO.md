# Manual de usuario

*Escrito para alguien que no es programador.*

## Qué hace esto

Mientras duermes revisa mercados de trabajo freelance, descarta el ruido, puntúa lo que queda
contra **tus** habilidades y tarifas, y te deja un resumen de una página para la mañana.

No es un buscador de empleo. Es un filtro. Si mira 300 publicaciones y te muestra 4, está
funcionando bien. Un resumen vacío es una respuesta real, no una falla.

## Abrirlo

```bash
./portable/serve.sh
```

Abre <http://127.0.0.1:8787> en tu navegador. `Ctrl-C` en la terminal lo detiene. El panel
solo es accesible desde tu propia computadora.

## La primera vez

La primera vez que lo abres, el radar no sabe qué puedes hacer, así que todo puntúa casi cero
y nada parece accionable. El Resumen Matutino te lo dirá y te llevará a **Configuración
inicial**. Pregunta cuatro cosas — quién eres, qué puedes hacer, cuánto cobras, y qué tan
establecido estás en las plataformas — y luego recalcula todo.

Dos minutos, una sola vez. Si te lo saltas, la herramienta no puede ordenar nada.

## Candidatas y oportunidades no son lo mismo

Esta distinción es el producto entero.

- Una **candidata** es cualquier cosa que entregó una fuente. Un escaneo nocturno produce cientos.
- Una **oportunidad accionable** es una de las pocas que sobrevivió al filtro.

El Resumen Matutino reporta ambas, por separado: *«421 candidatas revisadas · 9 accionables ·
412 descartadas automáticamente»*. Nunca te va a decir que hay 421 oportunidades.

La página Oportunidades muestra **solo las accionables** por defecto. Las candidatas
descartadas se conservan — no se borra nada — y puedes cambiar la vista a `Descartadas` o
`Todas las candidatas` para auditar qué se tiró. Hazlo de vez en cuando: así detectas si el
radar está descartando trabajo que sí querías.

## Las ocho páginas

**Resumen Matutino** — empieza aquí. La hora donde estás tú, cuándo miró el radar por última
vez, un botón **ESCANEAR AHORA**, el embudo de candidatas/accionables/descartadas, y las pocas
cosas que vale la pena abrir primero con la razón de cada una.

**Oportunidades** — la lista accionable, con filtros: por acción, por plataforma, por texto, y
seis órdenes. «Menos competencia» y «VE / hora» suelen ser más útiles que «Presupuesto».

**Preferencias** — lo que QUIERES. Distinto de Configuración, que es lo que PUEDES hacer.

**Embudo** — a qué postulaste y qué pasó. Aquí registras resultados reales.

**Añadir Oportunidad** — para sitios que el radar no puede leer solo. Pega un enlace, el texto
de la oferta, o un correo de alerta completo.

**Fuentes** — qué sitios se revisaron, cuáles funcionaron, cuáles fallaron y por qué. También
lista los sitios que esta herramienta deliberadamente **no** lee, con la razón.

**Histórico** — una fila por día y por corrida, para ver si el flujo de trabajo mejora o empeora.

**Configuración** — cada ajuste vigente y de dónde viene.

## Escanear cuando tú quieras

El programador nocturno no basta: las buenas ofertas aparecen durante el día. El botón
**ESCANEAR AHORA** del Resumen Matutino revisa las fuentes automáticas en ese momento y te
muestra el avance fuente por fuente.

- Si ya hay un escaneo corriendo (tuyo o el programado), el botón no arranca un segundo. Ver
  el mismo escaneo dos veces es imposible.
- Si una fuente falla, las demás continúan, y el resumen **dice** que quedó incompleto. Nunca
  te va a reportar éxito total cuando algo falló.
- El escaneo no usa ni necesita IA.

## Qué significa la puntuación

Un número de 0 a 100, y luego una de cuatro etiquetas:

| Etiqueta | Significado |
|---|---|
| **APPLY NOW** | Vale la pena escribir una propuesta hoy |
| **REVIEW TODAY** | Léela y decide |
| **WATCH** | Real, pero no vale tu tiempo ahora |
| **IGNORE** | Filtrada — normalmente habilidades equivocadas, sin presupuesto, o un requisito bloqueante |

Tres cosas la mueven:

1. **La capacidad multiplica todo.** Trabajo que no puedes hacer puntúa casi cero por grande
   que sea el presupuesto.
2. **El valor esperado por hora de tu tiempo** importa más que el presupuesto de portada. Un
   trabajo de $2,000 con 60 competidores puede valer menos que uno de $300 con 3.
3. **Tus preferencias** reordenan lo que queda, y lo dicen por escrito en la oportunidad misma.

## Qué significan los números de dinero

El importante es **VE por hora** — dólares ganados por hora de *tu propio* tiempo, contando
las horas que gastas en las propuestas que pierdes:

```
lo que podríamos facturar   lo que cobrarías de verdad, nunca por encima del presupuesto del cliente
− comisión de plataforma    Freelancer 10%, PeoplePerHour 20%, clientes directos 0%
− costo del equipo          solo las horas que realmente delegarías
= queda para tus horas
× probabilidad de ganar     = VALOR ESPERADO
÷ (tiempo de propuesta + tus horas de entrega × probabilidad) = VE POR HORA
```

Dos consecuencias que conviene entender:

- **El presupuesto del cliente es un techo, no tu ingreso.** Una oferta de $850 donde
  cobrarías $346 vale 8.5% × $346 menos comisiones, no 8.5% × $850.
- **Lo que no es un honorario de proyecto no recibe valor esperado.** Las ofertas solo por
  comisión, los empleos asalariados y los rangos comodín tipo «$10 – $100,000» se etiquetan
  como tales y no se ordenan como si pagaran. Es deliberado: un número ambiguo de seis cifras
  llegó a superar a todos los trabajos reales del tablero.

## Honestidad sobre los números

Cada cifra de una página de detalle lleva etiqueta:

| Etiqueta | Significa |
|---|---|
| **observado** | La fuente lo publicó — presupuesto, propuestas, fecha, gasto del cliente |
| **estimado** | Lo derivamos con una fórmula documentada — horas, probabilidad, valor esperado |
| **supuesto** | No había dato y se usó un respaldo — competencia sin publicar, comisión de plataforma |

Solo el primero es un hecho. Usa las estimaciones para ordenar, nunca como promesa. Verifica
antes de postular.

## Decirle qué quieres

**Preferencias** es una pregunta distinta a tu perfil de capacidad:

| Capacidad (Configuración → perfil) | Preferencia (página Preferencias) |
|---|---|
| «Sé Excel.» | «Quiero trabajo de Excel.» |
| «Puedo hacer investigación.» | «Prefiero investigación de construcción.» |
| «Mi equipo aguanta 30 horas.» | «Nada de más de 8 horas mías.» |

**Las restricciones duras eliminan.** Presupuesto mínimo, máximo de horas tuyas, máximo de
competidores, nada solo por comisión, nada asalariado, nada presencial, palabras prohibidas.
Lo que incumpla una sale de la lista accionable y dice qué regla rompió. Deja un número en `0`
para apagar esa regla.

**Las preferencias blandas reordenan** sin esconder nada: industrias, habilidades, tipos de
trabajo, idiomas, precio fijo, pago rápido, delegable, apto para IA. Cada efecto queda escrito
en la oportunidad — verás *«Preferencia: industria que pediste: construcción»* entre sus
razones. Nada se mueve en silencio.

Guardar preferencias recalcula todo de inmediato, así ves el efecto al momento.

## Marcar lo que haces

En cualquier oportunidad: **Marcar revisada**, **Guardar**, **Postulé**, **Entrevista**,
**Ignorar**, y **Registrar GANADA / PERDIDA / ME RETIRÉ / SIN RESPUESTA**.

Al registrar el resultado, llena el monto del contrato, **las horas que invertiste tú**, los
ingresos, lo realmente cobrado y las comisiones.

**Registrar resultados reales es lo más valioso que puedes hacer con esta herramienta.**
Cuando haya suficientes filas, la página Embudo compara lo que el modelo *predijo* contra lo
que realmente ganaste. Ese número es el que dice si vale la pena confiar en la puntuación.

## La hora que ves

Todo se guarda internamente en UTC y se muestra en tu zona horaria — la que pusiste en la
configuración inicial. El saludo («Buenos días / Buenas tardes / Buenas noches») sigue tu hora
local, no la del servidor. Si alguna vez ves una hora rara, revisa la zona horaria en
Configuración.

## Leerlo en el teléfono

Por defecto el panel solo responde en la computadora que lo corre. Para abrirlo desde el
teléfono en el mismo WiFi, pon esto en `~/.opportunity-radar/.env`:

```
RADAR_WEB_HOST=0.0.0.0
```

Reinicia `./portable/serve.sh`. **Hazlo solo en una red de confianza.** No hay contraseña.
Nunca lo expongas a internet.

## Cambiar el idioma

Inglés y español. Usa el selector de la esquina superior derecha — se recuerda. Para fijar el
idioma por defecto en una instalación nueva, pon `RADAR_LANG=es` en tu `.env`.

## Si una fuente falla

El Resumen Matutino muestra un aviso amarillo con qué fuente falló y por qué, y la página
Fuentes tiene el detalle. **Que una fuente falle nunca detiene a las demás.**

## Detenerlo

```bash
./portable/scheduler_remove.sh    # detiene el trabajo nocturno
./portable/uninstall.sh           # eso, más limpieza
```

## Privacidad

Todo se queda en tu computadora. Sin cuenta, sin nube, sin telemetría. Ver `PRIVACY.md`.

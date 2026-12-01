# Alarma Sentadillas (Android)

Alarma que **solo se apaga haciendo sentadillas**, al estilo de la misión «sentadillas» de Alarmy.
Detecta el movimiento con los sensores del teléfono (sostenido contra el pecho). Antes de usarla, una fase de
preconfiguración bayesiana la ajusta a ti con series de sentadillas, pruebas de falsación y preguntas de
verificación. Mientras suena, cierra el menú de apagado para que no se pueda apagar el teléfono..

## Obtener el APK

**GitHub Actions (sin instalar nada):** cada push a `main` compila el APK firmado (~3 min) y lo publica en
**Releases** como `SquatAlarm.apk`. **Android Studio:** `File → Open` → carpeta → **Run ▶**.

Todas las builds usan la misma clave (`keystore/squatalarm.jks`, contraseña `squatalarm`), así que cada APK nuevo
se instala encima del anterior sin desinstalar. Requisitos: Android 8.0+ (API 26).

## Primer uso

1. **Permisos** → concede todos (hasta 6 según la versión de Android; uno más con la misión del sensor). Si sale «A la app se le negó el acceso», ver [Permisos bloqueados](#permisos-bloqueados-y-play-protect).
2. **Preconfigurar** (unos 8–10 min, ver abajo). Se guarda sola al terminar. La pantalla queda encendida y, mientras
   graba un paso, «Volver» y el gesto Atrás se desactivan para que un toque accidental no borre el progreso.
3. **Probar detección**: cada sentadilla suma 1. Cuando un movimiento no cuenta, la pantalla dice por qué
   (p. ej. «el torso no se inclinó (¿solo brazos?)»).
4. **Probar alarma en 10 s**, bloquear el teléfono y esperar. En modo prueba hay botón para apagarla; en la real no.
5. Hora, días, número de sentadillas y **apagado de seguridad** (minutos tras los que se apaga sola si la detección
   fallara; es la única salida sin sentadillas). Activar el interruptor: la app avisa cuánto falta para que suene,
   y la línea «Próxima» lo sigue mostrando.

## Inicio suave y sonidos

Para no despertar a otros, con **Sonido → Inicio suave** (activado de fábrica) la alarma empieza con 90 s de
vibración y sonido bajo, sigue con 2 min de silencio y recién a los 3½ min suena completa. La pantalla de alarma
muestra cuánto falta, y las sentadillas (o el sensor) la apagan en cualquier fase. Se puede elegir el sonido y el
volumen de cada fase (el volumen es una fracción del máximo de alarma y se reimpone mientras suena; la alarma completa
no baja de 30 %). El apagado de seguridad cuenta desde el inicio suave. La vibración se relanza cada 4 s (Android
corta las vibraciones largas al apretar el botón de encendido o con otras vibraciones) y siempre se declara como de
alarma. **Probar vibración** vibra 3 s con el patrón de la alarma: si ahí no vibra, es un ajuste del teléfono
(vibración de alarmas o toda la vibración desactivada), no la app.

## Registro de mañanas y aprendizaje

Al apagar una alarma real (no la de prueba ni el apagado de seguridad) aparece, sobre la misma pantalla, un registro
de un toque por pregunta: sentadillas que hiciste de verdad (propone las contadas), cómo te sientes (🙂 😐 ☹), si
ayer tomaste alcohol o fumaste, a qué hora te acostaste (propone la de la vez anterior; ±15 min) y si te acostaste
con estrés. Tocar una opción elegida la desmarca; lo no respondido queda en blanco; «Omitir» (o Atrás) guarda solo lo
automático (hora y minutos hasta apagarla). Si la apagó el sensor, no pregunta sentadillas.

- **Aprendizaje:** las sentadillas declaradas y los sensores desde 30 s antes de la primera sentadilla contada (o
  los últimos 3 min) se suman a la evidencia de la preconfiguración con **peso 0,2**: una alarma vale la quinta
  parte de un paso de preconfiguración, y el rato quieto aporta como mucho las ventanas negativas de una falsación
  de 20 s. Así la preconfiguración «enfría» los cambios. Con cada alarma, la población del algoritmo genético
  (ver «Afinado genético») cría una generación y todos se evalúan con la preconfiguración y las alarmas guardadas
  (las más recientes, ~50 min de sensores; las más antiguas se olvidan). Si la detección cambia, la exigencia vuelve a ×1 (los
  parámetros nuevos ya reflejan cómo detectas). La detección cambia sola solo si otro individuo es **claramente mejor**: probabilidad posterior
  ≈ 97,5 % de mayor utilidad (aproximación normal, conservadora). En las pruebas automáticas, ni una alarma en que los
  parámetros no vieron ninguna sentadilla los cambia; recién la tercera seguida. Si cambian, la validación anterior
  queda como «sin validar». Las preconfiguraciones hechas antes de esta versión guardaban la evidencia de otra
  forma: hay que preconfigurar una vez más para que aprenda. Importar parámetros descarta esa evidencia (no corresponde a la
  calibración importada).
- **Resumen en la app** (tarjeta «Registro de mañanas»): por alcohol, tabaco, estrés y 7 h o más en cama, cuántas
  mañanas, ánimo medio (−1 a +1) y minutos hasta apagarla. **Exportar registro (CSV)**: una fila por mañana
  (`fecha, hora, inicio_ms, minutos_hasta_apagar, mision, contadas, reales, animo, alcohol, tabaco, acostarse,
  horas_en_cama, estres, aprendizaje`). Todo queda en el teléfono.

## Misión alternativa: caminar hasta un sensor de movimiento

En **Para apagar la alarma**, elige «Caminar hasta un sensor de movimiento». La alarma se apaga cuando llega una
notificación **nueva**, posterior al inicio de la alarma, de la app del sensor y con el texto elegido. Por ejemplo,
SwitchBot «sensor espacios: Movimiento detectado» si el sensor está en la cocina.

1. **Revisar permisos** → concede **Acceso a notificaciones**. Si sale «Ajuste restringido», usa el mismo
   procedimiento de abajo.
2. **Escribe el texto de la notificación** (p. ej. «Movimiento detectado»): sirve la de cualquier app con ese texto
   (al menos 6 letras). **O elígela de las notificaciones** para aceptar solo las de esa app: aparecen las visibles;
   si la del sensor no está, pasa frente a él y la nueva aparecerá en la lista. El texto se puede editar después. Por ejemplo, «Movimiento detectado» acepta cualquier sensor de esa app,
   mientras que «sensor espacios» acepta solo ese.
3. **Probar alarma en 10 s** y camina hasta el sensor.

La app lee la notificación con el permiso estándar de Android (`NotificationListenerService`). No captura la
pantalla y no guarda ni envía otras notificaciones; además, la app no tiene permiso de Internet. Limitaciones:
depende de que el sensor y su app avisen (internet, hub y nube del fabricante); si otra persona pasa frente al
sensor, también la apaga; si el sensor ya estaba en estado «movimiento», puede no avisar de nuevo hasta que se
despeje. Las notificaciones persistentes («en curso», como el estado de conexión de una app) se ignoran, porque
se re-publican al actualizarse y apagarían la alarma apenas empieza. Debajo del texto se ve la última notificación que
apagó la alarma (hora, app y texto), útil si se apagó antes de lo esperado. Si no llega nada, actúa el apagado de
seguridad. Si la misión está elegida pero falta la notificación del
sensor o el «Acceso a notificaciones», la alarma se apaga con sentadillas.

## Respaldo de parámetros

Al instalar una versión nueva **encima** de la anterior (misma firma), los parámetros se conservan; solo se pierden
al desinstalar. **Respaldo de parámetros → Exportar** guarda un archivo de texto (`squatalarm-parametros.txt`) en la
carpeta que elijas (Descargas, Drive…), con la preconfiguración, la alarma, la misión y el sensor. **Importar** lo
restaura. Al importar, cada valor se valida con su tipo y su rango (los de la interfaz); si el archivo no es válido,
no se cambia nada. Desde la versión con inicio suave, los parámetros se guardan donde Android los deja leer antes del
primer desbloqueo; una versión anterior instalada encima arranca con parámetros vacíos (exporta antes de volver a una
vieja; al reinstalar la nueva, los parámetros reaparecen).

## Preconfiguración bayesiana

### Pasos

Las series de 10 sentadillas (30–60 en total) van **intercaladas** con 8 pruebas de falsación de 20 s, para que el
modelo aprenda desde el inicio qué es y qué no es una sentadilla y para repartir la fatiga. Antes de cada paso se ve
un GIF de la postura. Un pitido marca el inicio y, en las falsaciones, también el final, porque con el teléfono contra
el pecho no se ve la pantalla. Tras cada paso la app dice cuánto contó y pregunta qué hiciste realmente; si el
conteo no coincide, la diferencia queda registrada como falsos positivos o falsos negativos.

<table>
<tr>
<td align="center"><img src="app/src/main/assets/guides/sentadilla.gif" width="150"><br>Serie de sentadillas</td>
<td align="center"><img src="app/src/main/assets/guides/quieto.gif" width="150"><br>Falsación: quieto</td>
<td align="center"><img src="app/src/main/assets/guides/caminar.gif" width="150"><br>Falsación: caminar</td>
<td align="center"><img src="app/src/main/assets/guides/sacudir.gif" width="150"><br>Falsación: sacudir</td>
</tr>
<tr>
<td align="center"><img src="app/src/main/assets/guides/inclinarse.gif" width="150"><br>Falsación: inclinarse<br>(rodillas rectas)</td>
<td align="center"><img src="app/src/main/assets/guides/brazos_lento.gif" width="150"><br>Falsación: solo brazos,<br>lento y vertical</td>
<td align="center"><img src="app/src/main/assets/guides/brazos_rapido.gif" width="150"><br>Falsación: solo brazos,<br>rápido</td>
<td align="center"><img src="app/src/main/assets/guides/acostado.gif" width="150"><br>Falsación: acostado,<br>brazos arriba (dos veces:<br>la segunda, de otra forma)</td>
</tr>
</table>

La línea punteada marca la altura del teléfono de pie y el punto verde su altura actual. Los brazos pueden bajar
el teléfono tanto como una sentadilla, pero no lo inclinan como el torso.

### Torso vs. brazos

Además de los umbrales de amplitud y tiempo, cada ciclo candidato se mide con tres rasgos que separan el torso de
los brazos y al que está de pie del que sigue en la cama:

- **Inclinación**: es el ángulo máximo entre la gravedad al inicio del ciclo y la gravedad durante el ciclo, medida
  en el marco del teléfono. Con el teléfono contra el pecho, el torso se inclina al bajar (típicamente 15–45°). Si
  se mueve el teléfono vertical con los brazos, la inclinación queda en ~0°. Si se inclina la cintura con las
  rodillas rectas, se pasa de 60°.
- **Pico máximo de aceleración**: los brazos mueven el teléfono mucho más bruscamente que el cuerpo entero.
- **Horizontalidad**: lo más cerca de la vertical que estuvo la pantalla durante el ciclo (0° = vertical, 90° =
  horizontal). De pie, con el teléfono contra el pecho, la pantalla pasa por la vertical al empezar a bajar (~0–20°).
  Acostado boca arriba y estirando los brazos hacia el techo, el teléfono queda horizontal todo el ciclo (~70–90°),
  aunque la aceleración vertical imite una sentadilla.

Un ciclo que cae fuera de la ventana de inclinación, supera el pico máximo o queda demasiado horizontal **no cuenta**
(veto).

### Modelo

Cada combinación θ de parámetros define una configuración del detector: umbral de bajada y de subida
(0,4–3,0 m/s²), tiempo mínimo bajada→subida (300/400/500 ms), pico máximo (sin límite, 12, 9, 7, 5,5, 4,5 o
3,5 m/s²), ventana de inclinación (mínimo 0/5/10/20°, máximo 180/90/60/45/30°) y horizontalidad máxima (sin
veto, 60° o 40°). En total son 918.540 combinaciones, y cada una tiene sus propios posteriores:

- sensibilidad S_θ ~ Beta(1 + VP_θ, 1 + FN_θ)
- especificidad E_θ ~ Beta(1 + VN_θ, 1 + FP_θ)

La previa es uniforme, Beta(1,1).

- **Unidad de análisis**: cada tramo se divide en ventanas del largo de una sentadilla tuya, calculado como la
  duración de la primera serie dividida por las sentadillas declaradas. En cada tramo, las sentadillas declaradas
  son positivas y el resto de las ventanas son negativas. Si la app cuenta de más, el exceso son falsos positivos;
  si cuenta de menos, el faltante son falsos negativos.
- **Actualización por paso**: tras cada paso, solo ese tramo se re-analiza con todas las θ y los conteos se suman,
  porque el modelo es conjugado. Los vetos se aplican después del análisis, lo que da exactamente el mismo resultado
  que contar en vivo, y una prueba automática lo verifica. El detector pasa a la θ con mayor utilidad esperada a
  posteriori, **w·E[S] + (1−w)·E[E]**: la «exigencia» se adapta paso a paso y se ve en vivo en el paso siguiente.
- **Empates**: gana el veto menos restrictivo, porque sin evidencia de trampa no se impone uno, y después el centro
  de la meseta de umbrales.
- **Afinado genético**: la grilla solo prueba valores fijos y los conteos no distinguen un corte pegado a la trampa
  observada de uno con margen. Al terminar la preconfiguración, una población de 40 detectores con parámetros
  continuos parte de la mejor θ de la grilla y evoluciona 25 generaciones (torneo, cruce uniforme, mutación
  gaussiana, elitismo); la aptitud es la misma utilidad bayesiana. Tres reglas salieron de simular usuarios:
  - **Margen**: al elegido se le ubica cada parámetro dentro de su meseta (el tramo de valores con la misma
    utilidad). Los umbrales van al centro; los vetos, a un tercio del lado de tus sentadillas, porque el torso las
    repite casi iguales y las trampas varían mucho más de un día a otro.
  - **Holgura**: una sentadilla de la preconfiguración solo vale como detectada si pasaría los vetos apretados
    (pico −0,5 m/s², inclinación +2°/−5°, horizontalidad −5°). Sin esto, un corte a 2° de las sentadillas grabadas
    daba 30/30 en la calibración y 25 % con sentadillas nuevas.
  - **Variedad**: la trampa acostado se graba dos veces, la segunda «de otra forma». Las trampas que más pasaban
    eran variantes que no se habían grabado.

  La población se guarda junto con los tramos grabados y sigue evolucionando con las alarmas.
- **Resultados**: medias posteriores con intervalos de credibilidad del 95 % (colas iguales, cuantiles exactos de la
  Beta), la traza de aprendizaje paso a paso, la comparación con los valores por defecto y el conteo por paso. El
  peso w se cambia al final y el resultado se recalcula (la grilla al instante; el genético vuelve a evolucionar).
- **Validación** (opcional, recomendada): 10 sentadillas, caminar y solo brazos, con datos que **no** se usaron en
  el ajuste. Muestra el posterior, P(S ≥ 0,8) y P(E ≥ 0,9). Las cifras de entrenamiento son optimistas porque θ se
  eligió con esos mismos datos; las de validación no.

## Permisos bloqueados y Play Protect

Son dos bloqueos distintos.

### 1. «A la app se le negó el acceso» / «Ajuste restringido» (Android 13+)

Android bloquea **Servicio de accesibilidad**, **Mostrar sobre otras apps** y **Acceso a notificaciones** (y en Android 15, otros más) en las apps
instaladas desde un APK descargado. **No lo bloquea Google Play y no hay que pedirle nada a nadie**: se desbloquea en
el teléfono, una vez por app.

1. En la app, ve a **Permisos** → **Conceder** en el permiso bloqueado → aparece el aviso → **Cerrar**. Este intento
   es necesario: la opción del paso 2 solo aparece después.
2. Toca **Abrir info de la app** (en la misma pantalla de Permisos), o ve a Ajustes → Aplicaciones → Alarma
   Sentadillas. Ahí: **⋮** (arriba a la derecha) → **Permitir ajustes restringidos** → confirma con tu PIN o huella.
3. Vuelve a **Permisos** y toca **Conceder** en ambos.

Si no ves la opción, busca «restringidos» en el buscador de Ajustes; algunas capas de fabricante la cambian de lugar.

### 2. Aviso de Play Protect («App no reconocida», «puede robar tu información»)

- **Para instalar**: toca **Más detalles → Instalar de todas formas**. Si esa opción no aparece, ve a Play Store →
  tu perfil → **Play Protect** → ⚙️, desactiva **Analizar apps con Play Protect**, instala y vuelve a activarlo.
- **Para pedirle a Google que deje de marcarla** (opcional): usa el
  [formulario de apelación de Play Protect](https://support.google.com/googleplay/android-developer/contact/protectappeals).
  Pide correo, nombre de desarrollador, paquete `com.squatalarm.app`, el **SHA-256 del APK** analizado en VirusTotal
  y una justificación. Primero sube el APK a [virustotal.com](https://www.virustotal.com): al terminar el análisis,
  la pestaña *Details* muestra el SHA-256 para copiarlo. Google no responde y la decisión es final. Cada build nuevo
  tiene otro SHA-256.

  Justificación lista para pegar:

  > SquatAlarm is a personal, open-source alarm clock (https://github.com/AGSCL/SquatAlarm) that only turns off after
  > the user performs squats detected with the accelerometer. It uses AccessibilityService exclusively to close the
  > power menu while the alarm is ringing, and SYSTEM_ALERT_WINDOW only to bring the alarm screen back to the
  > foreground. The app does not request the INTERNET permission, so it cannot transmit any data. The source code
  > and the build pipeline (GitHub Actions) are public.

- **La vía que elimina ambos avisos**: publicarla en Google Play (cuenta de desarrollador, track de prueba interna).
  Instalada desde Play, no hay ajustes restringidos ni aviso de Play Protect. Google exige declarar el uso de
  Accesibilidad.

## Cómo funciona

- `squat/SquatCounter.kt` (Kotlin puro): proyecta la aceleración lineal sobre la gravedad, la filtra (~2–3 Hz) y busca
  el patrón de una sentadilla (lóbulo negativo → lóbulo positivo). Mide la inclinación del ciclo y aplica los vetos.
- `squat/Tuner.kt`: `BayesTuner` (posteriores por combinación, actualización por paso), `BetaDist` (CDF y cuantiles
  exactos), conteos por ventanas.
- `squat/SquatDetector.kt`: capa de sensores (gravedad + aceleración lineal; respaldo con acelerómetro).
- `alarm/`: `setAlarmClock` → servicio en primer plano (fases de `RingPlan`: suave, silencio y completa; sonido,
  volumen y vibración de cada fase; wakelock) →
  pantalla sobre el bloqueo, fijada (`startLockTask`). Atrás y volumen no hacen nada. Un vigilante la vuelve a traer
  al frente, salvo durante una llamada o con el marcador abierto (para poder llamar a emergencias; la alarma sigue
  sonando).
- `block/PowerMenuBlockerService` (accesibilidad): cierra el menú de apagado en cuanto aparece. Si el teléfono igual
  se reinicia (botón de encendido 10+ s), la alarma vuelve a sonar al encender, aun sin desbloquear. Para el bloqueo total
  del menú, ver «device owner» abajo.

### Bloqueo al 100 % (opcional, avanzado)

Requiere un teléfono sin cuentas configuradas y ADB:
`adb shell dpm set-device-owner com.squatalarm.app/.block.AdminReceiver`. En este modo, mientras suena **no hay forma
de llamar a emergencias** y la app no se puede desinstalar. Para revertir: en la app, **Quitar bloqueo al 100 %** (la
tarjeta solo aparece en este modo); `adb shell dpm remove-active-admin` no funciona con el APK de Releases.

## Pruebas y herramientas

- `core-check/run.sh`: compila el código puro (contador, vetos, motor bayesiano, Beta, archivo de respaldo, regla
  del sensor, fases del inicio suave) con el Kotlin embebido de Gradle y
  corre las pruebas con señales sintéticas. Verifica que los vetos atrapan los brazos, que los cuantiles coinciden con
  SciPy, que la actualización incremental coincide con la evaluación desde cero y que el peso actúa en la dirección
  correcta. Solo necesita `gradle`.
- `core-check/run.sh sim-body.kts`: simulación de usuarios. Cada usuario simulado tiene su forma de hacer
  sentadillas, de sostener el teléfono y de hacer trampa acostado (almohadas, giro del teléfono); se preconfigura con
  sus datos y se mide con datos nuevos, incluidas variantes de la trampa y 30 mañanas de alarmas. Los rangos de cada
  rasgo son supuestos, no mediciones: sirve para comparar estrategias de aprendizaje, no para predecir cifras
  reales. `SIM_USERS` y `SIM_SEED` cambian cuántos y cuáles. Con 100 usuarios que no se usaron para elegir las
  reglas (`SIM_SEED=2000`): la trampa acostado contaba alguna sentadilla en el 16 % de los usuarios con la grilla
  sola y en el 5 % con el genético (14 % si se recuestan 10° más que al preconfigurar; 40 % con una variante
  extrema); usuarios con menos del 95 % de sus sentadillas contadas, 6 % → 1 %; con algún falso positivo de pie,
  35 % → 17 %.
- `tools/make_guides.py`: regenera los GIFs de postura (requiere Pillow).

## Limitaciones

- Ningún sensor del teléfono puede impedir del todo la trampa: quien mueva el teléfono con los brazos **imitando a la
  vez** amplitud, ritmo e inclinación del torso puede engañarlo. Las falsaciones miden cuán difícil es; «solo brazos,
  lento» es la más exigente.
- Tras un reinicio (p. ej. una actualización de noche), la alarma se reprograma y suena **aunque nadie haya puesto el
  PIN** (Direct Boot). Hasta ese primer desbloqueo, si el sonido elegido no está disponible suena el predeterminado o
  un pitido incluido en la app, y la misión del sensor se reemplaza por sentadillas (la app del sensor aún no corre).
- Algunas capas de fabricante (Xiaomi, Huawei) matan servicios en segundo plano: concede «sin restricción de batería»
  y, si existe, «inicio automático».

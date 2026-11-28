# Guion To-Be para supervisores de obra

## Preparación y moderación

Reclute supervisores que registren información de obras. Prepare cuentas y datos ficticios equivalentes en A y B. Registre build, origen de datos, versión, asignación y dispositivos. Ensaye los flujos antes de citar participantes. Mantenga dispositivo, tiempo disponible y volumen de datos equivalentes. Alterne por experimento el orden A/B y B/A, con casos y períodos distintos de la misma dificultad. En los ensayos de métricas de autonomía o tiempo, reserve las preguntas de exploración para después del cronometraje. Lea «Evaluamos este flujo. ¿Autoriza la grabación académica de la pantalla y el audio? Avise cuando considere que terminó o si necesita ayuda». Registre cada solicitud y apoyo, el momento de inicio, el resultado frente a la clave y el cierre. Si una persona participa en varias tarjetas, mantenga su código y programe bloques distintos.

## EC01 · Registro guiado de materiales (H01)

- **Preparar.** En cada versión precargue tres materiales con 100 unidades de stock cada uno, unidades coherentes y proveedores registrados. Prepare seis fichas de operación por supervisor con tres entradas (10, 15 y 20) y tres usos (5, 10 y 15) sobre esos materiales, emparejados en el mismo orden. La clave final del ejemplo es 105 unidades de cada material. En B puede variar los nombres y mantener volúmenes y restricciones equivalentes. Reserve una ficha inválida para exploración posterior, fuera de las seis operaciones.
- **Leer.** «Ejecute los movimientos de esta ficha en la obra indicada y avíseme cuando termine. Después de cada movimiento verifique el saldo que muestra el sistema».
- **Comparar y registrar.** A usa el flujo de entrada/uso habitual. B muestra el flujo guiado con validación y stock visible. Conserve primera confirmación, saldos, historial, intentos, errores, minutos de corrección y captura autorizada. Pregunte «¿Qué le indicó que la cantidad y el tipo de movimiento eran correctos?». M01 se verifica por operación al primer intento (39/48 en B), y F01 por ahorro de corrección (20 %).

## EC02 · Registro rápido de asistencia (H02)

- **Preparar.** Use dos obras con 12 trabajadores activos y una fecha elegible por condición sin asistencia previa. Nómina patrón por condición: 8 presentes, 2 tardanzas, 1 ausencia y 1 justificado, con fichas nominales equivalentes.
- **Leer.** «Registre en esta obra la asistencia de hoy según la nómina. Avíseme cuando toda la jornada esté registrada».
- **Comparar y registrar.** A usa el formulario habitual. B usa la lista rápida. Verifique todos los trabajadores y estados, incluidos los distintos de presente. Guarde el listado final y los minutos de registro y corrección. Pregunte «¿Cómo se aseguró de que todos quedaron registrados?». M02 exige 8/8 jornadas completas en B y F01 un ahorro del 20 %.

## EC03 · Tablero de tareas prioritarias (H03)

- **Preparar.** Arme cinco conjuntos por versión con prioridad y vencimiento visibles. Defina antes el caso principal y la regla de respuesta, por ejemplo, tarea crítica con fecha de vencimiento más próxima entre las pendientes. Dé a cada caso un único resultado correcto. Como caso de referencia, prepare «Revisar encofrado» crítica y vencida ayer, otra crítica con vencimiento mañana y una completada vencida antes.
- **Leer.** «Identifique qué tarea pendiente requiere atención primero según esta regla y dígame su nombre y fecha límite».
- **Comparar y registrar.** A presenta la lista actual; B, el tablero que destaca prioridades y vencimientos. Para M03 evalúe el caso principal correcto en ≤ 2 min (7/8 en B). Guarde la selección, cronómetro, errores, consultas y minutos de coordinación para F01 (15 % de ahorro). Pregunte «¿Qué dato del tablero le permitió decidir qué atender primero?».

## EC06 · Generación asistida de reportes (H06)

- **Preparar.** Use dos semanas ficticias de distinta obra y dificultad equivalente con fuentes de avance, inventario/movimientos, asistencia, tareas, maquinaria e incidentes. Acuerde la plantilla, campos obligatorios y formato de entrega antes de la sesión.
- **Leer.** «Prepare y entregue el reporte de la semana indicada con la información que solicita esta plantilla. Avise cuando esté listo».
- **Comparar y registrar.** En A entregue datos fuente y una plantilla vacía, e impida el acceso al consolidado. En B, permita generar el reporte a partir de los datos registrados. Conserve archivo, comprobación por campo, minutos de elaboración, revisión y corrección, y costos directos. Registre incumplimientos del método asignado aparte y preserve todos los intentos. Pregunte «¿Qué verificó antes de darlo por terminado?». M06 exige 40 % de reducción de la mediana, M07 8/8 reportes completos en B y F02 30 % de ahorro.

## Q11 y EC08 · Borradores sin conexión y sincronización (H08)

- **Entrevista exploratoria previa.** Pregunte «¿En qué momentos de la jornada, desde qué dispositivo y con qué conectividad registran los supervisores la información de obra?». Sondee «Cuénteme el último registro que hizo, desde que ocurrió el hecho hasta que quedó guardado», «¿Qué hizo la última vez que perdió la señal?» y «¿Tuvo que registrar el dato de nuevo?». Registre momento, dispositivo, ubicación general, tipo de dato, conectividad, reingreso y excepciones.
- **Preparar.** Use Android en un entorno aislado, dos obras equivalentes, cinco movimientos ficticios por condición, catálogo cargado y saldos conocidos. En B confirme antes que el API anuncia sincronización idempotente. Defina cortes equivalentes, consulte el saldo y el historial de partida y acuerde el instante que marca la recuperación de red. A mantiene el registro habitual, sin usar el módulo de borradores.
- **Leer.** «La conexión de la obra se interrumpió. Procese estos cinco movimientos. Cuando recupere la conexión, complete la operación por el medio disponible y compruebe el resultado».
- **Comparar y registrar.** En A observe los fallos y el reingreso manual. En B observe guardado, persistencia y envío. Anote identificadores seudonimizados, marcas de tiempo, campo por campo, saldo y filas únicas del historial. Verifique si cada registro B queda íntegro dentro de 5 min (M09, 36/40) y mida minutos de reingreso o corrección (F01, 20 %). Deje cualquier prueba adicional de reinicio o reintento dirigida por el equipo como evidencia técnica aparte. Pregunte «¿Cómo supo qué quedó guardado y qué estaba pendiente?».

Para EC05 y EC07 use el [guion compartido](to-be-validation-interviews-contractors.md) y mantenga la escala total de cada tarjeta. Incluya a supervisores nuevos en EC09 antes de exponerlos al producto. Cierre con «¿En qué paso dudó más?», «¿Qué tuvo que hacer dos veces?» y «¿En qué situación del trabajo le resultaría distinto?». Complete la [ficha To-Be](to-be-validation-record-template.md).

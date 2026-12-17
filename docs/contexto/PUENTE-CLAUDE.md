# Puente Claude (Google Sheets)

Copia de toda la app en una hoja de Google, más una Bandeja para que un asistente anote cambios.
Código: bloque "PUENTE CLAUDE" de `tracy-system.html` (buscar `PUENTE_MODULOS`).

## Reglas

- Firestore es la única fuente de verdad. La hoja se reescribe entera desde la app en cada sincronización.
- Interruptor en Ajustes > Puente Claude, apagado por defecto, guardado por dispositivo en
  `localStorage.steadfast_puente_claude`. Con el interruptor apagado no corre nada nuevo.
- Permiso: Google Identity Services (token client) con el `drive.file` (la app solo ve la hoja que crea).
  Mismo ID de cliente que `trabajos.html`. El login de Firebase no cambia.
- El token dura 1 hora. Cuando vence, la sync automática espera y el primer toque en cualquier parte de la app (con el flag encendido) abre la ventana de Google para renovarlo; también sirve "Sincronizar ahora". Los navegadores bloquean popups sin toque, por eso no se renueva solo.
- Firestore: `usuarios/{uid}/puente/config` (id de la hoja, fecha del backup previo) y
  `usuarios/{uid}/puente/aplicados` (`ids.<id_bandeja> = { r, en, fila, sheetId, accion }`).
  Necesita la regla `match /puente/{docId}` de `firestore.rules` (sumarla, nunca reemplazar las reglas).
- El id de la hoja nunca va al repo.

## Cuándo sincroniza

Al abrir (después del primer snapshot de Firestore), cada 15 minutos con la app visible, y con "Sincronizar ahora".
Orden: importar Bandeja, después escribir el espejo. Antes de la primera importación guarda
`usuarios/{uid}/backups/pre-puente-<fecha>` (los `pre-*` no entran en la rotación de 15 backups).

## Pestañas espejo (solo lectura)

Info, Resumen, Inicio, Tareas, Comentarios, Etiquetas, Habitos, Registro_Habitos, Metas, Metas_Pasos, Visualizacion, Progreso,
Premios, Reloj, Movimientos, Por_cobrar, Tarjeta_y_deudas, Pagos_fijos, Categorias, Cuadre_banco, Trabajos, Ajustes.
Para sumar un módulo: una entrada `{ hoja, cols, filas }` en `PUENTE_MODULOS`. El Resumen llama a las mismas
funciones de la app (`pf_saldoCuenta`, `pf_monthStats`, `pf_calcQueda`, `pf_pendingCardDebt`, `pf_fixedStatus`,
`calcularRachaGlobal`, `calcularHabitosHoy`).

Tareas suma al final `comentarios_cant` y `ultimo_comentario` ("AAAA-MM-DD HH:MM · autor: texto").
Comentarios: `tarea_id, titulo_tarea, comentario_id, fecha, autor (yo/claude), texto, imagenes` (cantidad; las imágenes no van a la hoja), solo los no borrados de tareas activas, del más nuevo al más viejo.

## Bandeja (lo único que escribe el asistente)

Columnas A..S: id_bandeja, creado, accion, objetivo_id, titulo, notas, estado, prioridad, fecha, hora,
duracion_min, monto, tipo, categoria, metodo, resultado, aplicado_en, cuenta, rana. Todas en formato texto.
Fechas `AAAA-MM-DD`, horas `HH:MM`, montos enteros en guaraníes. Solo se procesan filas con `resultado` vacío.

| accion | usa | notas |
| --- | --- | --- |
| crear_tarea | titulo; opcional notas (comentario de Claude), fecha (fecha límite, `AAAA-MM-DD`; con hora suma además el recordatorio de ese día), duracion_min (5-480), rana (sí/no) | id nuevo `tarea_pb_<id_bandeja>` |
| actualizar_tarea | objetivo_id + titulo / notas (comentario de Claude; solo notas no cambia la tarea ni su updatedAt) / fecha (fecha límite; `sin fecha` la quita; con hora suma recordatorio) / duracion_min / rana | |
| completar_tarea | objetivo_id (sin notas) | |
| comentar_tarea | objetivo_id + notas (hasta 2000 caracteres); nada más | id `com_pb_<id_bandeja>`, autor `claude` |
| reabrir_tarea | objetivo_id (tiene que estar completada) | |
| marcar_habito | objetivo_id (id del hábito), fecha (no futura) | pone el check en sí |
| crear_movimiento | tipo (gasto/ingreso), monto, categoria (existente), fecha (no futura), cuenta (trabajos/sueldo), metodo solo en gastos (efectivo/debito/credito), notas | id `tx_pb_<id_bandeja>`; crédito = siempre Trabajos |

Rechazadas: crear_subtarea, prioridad en tareas (no existe todavía), notas en completar/reabrir, borrar, ajustes, metas, deudas, pagos fijos.
La rana del día es siempre manual: el asistente la marca solo si Agustín se lo pide. Puede haber hasta 3 ranas por día: rana = `sí` marca la tarea como rana de hoy (`ranaFecha`), `no` la quita. Si ya hay 3 y la tarea no es una de ellas, la fila da error ("ya hay 3 ranas hoy...") y no se aplica nada. En la pestaña Tareas `rana_hoy` es sí/no según `ranaFecha`; en Resumen están "Ranas de hoy" (con la lista numerada) y "Ranas hechas hoy".

Cuatro candados contra duplicados: resultado vacío; reserva del id_bandeja en `puente/aplicados` con transacción;
ids fijos derivados del id_bandeja (el merge por id los junta); guardado con `saveToFirestore()` (merge + guard).

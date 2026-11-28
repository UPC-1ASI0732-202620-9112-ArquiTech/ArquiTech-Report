# Lista de comprobación heurística de ArquiTech

Revise por separado Landing Page, Frontend Web y Android. Por caso anote fecha, versión, dispositivo/ancho, idioma, rol, obra de prueba, red, pasos, resultado esperado, resultado observado, severidad, evidencia y HU, pregunta o EC relacionada. Use un entorno de datos ficticios para operaciones de escritura.

| Área | Comprobación reproducible | Trazabilidad |
| --- | --- | --- |
| Landing e idioma | Abra un perfil limpio con preferencia ES y otro EN. Cambie el idioma, recargue y compruebe propuesta, plan, navegación, CTA, acceso Web y formulario en el mismo idioma. | Hallazgo 1 de AV2, EC10 |
| Landing y contacto | Recorra menú, segmento, campos, mensajes de validación y copia del correo con teclado; compruebe qué se comunica antes de abrir el cliente de correo y qué sucede si no hay uno. Registre el canal probado. | EC10, Q15 |
| Web y arquitectura | Entre sin obra elegida, después con cada rol. Verifique aviso, navegación y alcance de la obra. En una pantalla estrecha compruebe tarjetas, etiquetas y menú de acciones. | EC04, EC09 |
| Web e inventario | Busque un material existente antes de registrar una compra. Verifique stock, unidad, campos obligatorios, error por cantidad inválida y distinción entre entrada, uso y alta. Inspeccione si hay aviso ante un nombre similar. | Hallazgo 2 de AV2, EC01, EC05 |
| Web y formularios | Compruebe el texto de RUC antes de escribir y después de un valor inválido. Recorra con teclado y lector de pantalla etiquetas, obligatoriedad, errores y regreso del foco al cerrar el diálogo. | Hallazgo 3 de AV2, auditoría recibida 17–19 |
| Web y guía | Abra la vista mejorada con perfiles nuevos. Observe si cada rol identifica su primera tarea, la obra seleccionada y el contexto al regresar a Proyectos. | Hallazgo 4 de AV2, EC09 |
| Web y asistencia | Use una fecha sin registros, otra con historial y un fallo de red controlado. Compruebe filtro, estado vacío, acción de salida y permisos. | Hallazgo 5 de AV2, EC02 |
| Web y alertas/reportes | Compruebe nombres y estados, navegación al registro de origen, condición de alerta y presencia de acciones de PDF por rol. Compare el documento exportado con el periodo y campos del reporte. | EC06, EC07 |
| Android y diseño inclusivo | Con ambos roles, aumente el texto, active contraste, reduzca movimiento y navegue con TalkBack por Proyectos, Materiales, Personal y Más. Anote focos, cambios de pantalla y controles fuera de vista. | EC04, EC09 |
| Android y conectividad | Con catálogo precargado, pierda la red, guarde un borrador ficticio, cierre y vuelva a abrir. Verifique que estados y mensajes expliquen qué quedó local y cuándo se habilita el envío. En un entorno compatible, pruebe confirmación, saldo, historial y el manejo de un reintento. | EC08 |

## Severidad y estado

Use la escala de 6.4.2.3. **1** superficial y fácil de superar, **2** menor, **3** mayor de alta prioridad, **4** muy grave e impide continuar. Justifique el nivel por frecuencia, impacto y recuperación. Conserve la severidad del hallazgo histórico en su registro.

Identifique la fuente de cada resultado como observación de entrevista, inspección técnica, corrección localizada en código, corrección verificada o validación con usuarios pendiente. Adjunte versión y referencia de la prueba o grabación cuando exista. Si una prueba cubre un estado distinto al observado originalmente, registre la diferencia.

Al trasladar los resultados al formato del Anexo D del Project Statement, indique el producto evaluado y las tareas incluidas y excluidas. En la tabla resumen indique problema, severidad y heurística o principio. Para cada problema agregue descripción, evidencia disponible y recomendación.

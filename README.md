Admin:
admin@colegio.com enritec05

Coordinadores:
san.porta2@gmail.com
tecnologia.camporeal@gmail.com

Maestros:
profesor de Ciencias Primaria	profe3@gmail.com
profesor de Ciencias Primaria	Matematica Mat-101	6to - Sección A

profesor de Tecnologia Secundaria	profesor@gmail.com


Estudiantes:

Estudiante de Matematica	6to
Sección "A"	frezconde@gmail.com
✏️
🗑️
	EST-002	Estudiante de ciencias 2	1ro básico
Sección "A"	enritec@gmail.com	Activo	
✏️
🗑️
	Estudiante de Tecnologia	1ro básico
Sección "A"	mymacbook.os15@gmail.com

supabase: elvis.santizob@gmail.com - tecnologia.camporeal


--------------------------------------------------------------------------------------------------

Fix: Módulo de Mensajería — "No hay usuario seleccionado"
Diagnóstico del Problema
El sistema de mensajería falla al intentar enviar un mensaje porque hay dos inconsistencias críticas entre el módulo de mensajería y el resto de la aplicación.

Causa Raíz Identificada
❌ Problema 1 — Tabla incorrecta: perfiles vs profiles
El resto de la aplicación usa la tabla llamada profiles (en inglés):

js
// Línea 1295 — login y autenticación
.from('profiles')
// Línea 1501 — carga de estudiantes
.from('profiles')
// Línea 1620, 2155 — crear/actualizar usuarios
.from('profiles')
Pero el módulo de mensajería (agregado en la última actualización) usa una tabla llamada perfiles (en español):

js
// Líneas 8592, 8602, 8614, 8633, 8657, 8696 — mensajería
.from('perfiles')
➡️ Esa tabla no existe en Supabase. Por eso getDestinatariosDisponibles() siempre retorna [] (array vacío), y el modal jamás puede pre-seleccionar un destinatario.

❌ Problema 2 — Columnas incorrectas: nombre + apellido vs nombre_completo
El módulo de mensajería busca columnas nombre y apellido separadas:

js
// getDestinatariosDisponibles — líneas 8593, 8604, 8616, 8634, 8658
.select('id, nombre, apellido, rol')
// getNombrePerfil — línea 8697
.select('nombre, apellido')
// Construcción del nombre — línea 8700
const nombre = data ? `${data.nombre || ''} ${data.apellido || ''}`.trim() : 'Desconocido';
Pero la tabla real profiles tiene una sola columna llamada nombre_completo:

js
// Líneas 1673, 1779, 2313, 2442, 2667 — resto de la app
nombre_completo: nombreCompleto
➡️ Aunque se corrigiera el nombre de la tabla, el select retornaría nombre=null y apellido=null, dejando los destinatarios con nombre vacío.

Flujo del error (paso a paso)
Usuario hace clic en "✉️ Nuevo Mensaje"
Se llama openNuevoMensajeModal()
Que llama getDestinatariosDisponibles()
Que consulta .from('perfiles') → tabla inexistente → retorna []
El código detecta destinatarios.length === 0 y muestra:
⚠️ No tienes destinatarios disponibles para enviar mensajes.

El modal ni siquiera se abre, por eso el campo msgPara no existe
Si el modal llegara a abrirse, enviarNuevoMensaje() haría document.getElementById('msgPara')?.value → undefined → muestra "Selecciona un destinatario"
Cambios Propuestos
IMPORTANT

Solo se modificarán las funciones del módulo de mensajería (líneas 8585–8703). Ningún otro módulo será tocado.

Módulo de Mensajería — index.html
1. getDestinatariosDisponibles() (líneas 8585–8668)
Cambiar todas las referencias .from('perfiles') → .from('profiles')
Cambiar .select('id, nombre, apellido, rol') → .select('id, nombre_completo, rol')
2. getNombrePerfil() (líneas 8692–8703)
Cambiar .from('perfiles') → .from('profiles')
Cambiar .select('nombre, apellido') → .select('nombre_completo')
Cambiar la construcción del nombre: data.nombre || '' + data.apellido || '' → data.nombre_completo || ''
3. openNuevoMensajeModal() — construcción de opciones del select (líneas 8861–8865)
Cambiar (p.nombre || '') + ' ' + (p.apellido || '') → (p.nombre_completo || '')
Verificación
Después de los cambios:

Hacer clic en "✉️ Nuevo Mensaje" → el modal debe abrirse con la lista de destinatarios
Seleccionar un destinatario, escribir asunto y mensaje → clic en "📨 Enviar Mensaje"
Debe mostrarse "✅ Mensaje enviado correctamente" y redirigir a la bandeja de enviados
El destinatario debe ver el mensaje en su bandeja de recibidos
Resumen de Líneas a Modificar
Líneas	Función	Cambio
8592	getDestinatariosDisponibles (admin)	'perfiles' → 'profiles', 'id, nombre, apellido, rol' → 'id, nombre_completo, rol'
8602	getDestinatariosDisponibles (coordinador)	Mismo cambio
8614	getDestinatariosDisponibles (maestro - staff)	Mismo cambio
8633	getDestinatariosDisponibles (maestro - estudiantes)	Mismo cambio
8657	getDestinatariosDisponibles (estudiante)	Mismo cambio
8696	getNombrePerfil	'perfiles' → 'profiles', 'nombre, apellido' → 'nombre_completo'
8700	getNombrePerfil - construcción del nombre	Usar nombre_completo en lugar de nombre + apellido
8863	openNuevoMensajeModal - opciones select	Usar nombre_completo en lugar de nombre + apellido

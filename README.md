# Agenda-ABP
ABP Avance programacion: castro, hernandez. murillo
Proyecto ABP: Plannova
Agenda/ Calendario
Aplicación tipo calendario para organizar las actividades del día y recordar fechas importantes como cumpleaños y aniversarios, clasificando cada una por categoría.
1. Contexto del problema
Muchas personas olvidan tareas pendientes, cumpleaños o aniversarios porque anotan todo en lugares distintos: notas sueltas, mensajes, papelitos o simplemente en la memoria. Esto provoca que se pasen por alto eventos importantes y que sea difícil saber qué hay que hacer cada día.
Plannova busca resolver este problema ofreciendo un solo lugar donde el usuario pueda:
•	Anotar lo que tiene que hacer en el día.
•	Registrar fechas de eventos importantes (cumpleaños, aniversarios, citas, reuniones, etc.).
•	Clasificar cada actividad por categoría para encontrarla y organizarla fácilmente.
2. Análisis de requerimientos
Funcionales:
N.º	Funcionalidad	
RF1	Visualizar el calendario	-- Mostrar un calendario donde se vean los días y las actividades registradas.
RF2	Agregar actividades	-- Crear una nueva entrada con título, fecha, hora (opcional) y descripción.
RF3	Clasificar actividades	-- Asignar una categoría a cada entrada: Tarea, Cumpleaños, Aniversario, Evento importante, Otro.
RF4	Editar actividades	-- Modificar los datos de una actividad ya creada.
RF5	Eliminar actividades	-- Borrar actividades que ya no se necesiten.
RF6	Marcar como completada	-- Indicar que una tarea ya fue realizada.
RF7	Filtrar y consultar	-- Ver las actividades de un día específico o filtrarlas por categoría.
RF8	Guardar la información --	Almacenar los datos para que no se pierdan al cerrar la aplicación.
No funcionales 
 < Facilidad de uso: interfaz sencilla e intuitiva.
 < Rendimiento: respuesta rápida al agregar, buscar o mostrar actividades.
 < Persistencia: los datos deben conservarse entre sesiones.
 < Claridad visual: cada categoría puede identificarse con un color distinto.

Ejemplo: 
	
Tarea	--Entregar el informe
Cumpleaños	-- Cumpleaños de mamá
Aniversario	-- Aniversario de bodas
Evento importante --	Reunión, cita médica, examen
Otro	-- Cualquier actividad que no encaje arriba


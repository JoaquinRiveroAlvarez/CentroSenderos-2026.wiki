La arquitectura correcta sería:

admin: acceso total.
equipo: ABM completo de pacientes y profesionales; turnos solo lectura.
profesional: creación/consulta de pacientes y únicamente sus propios turnos.
Eliminar AdministradorEquipo: el administrador ya puede hacer todo.
Identity será la única fuente real de permisos.
Profesional.RolAsignado dejará de decidir autorizaciones.
La asignación de roles se hará desde la administración de usuarios, no desde el formulario profesional.

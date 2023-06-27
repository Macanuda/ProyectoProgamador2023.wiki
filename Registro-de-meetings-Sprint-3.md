# Sprint Planning - Sprint 3:

Fecha de inicio: 22/05/2023
Fecha de fin: 04/06/2023

## Daily 22/05:

Durante la reunión diaria del 22/05, se revisó el avance del Sprint 2 y se verificó si se cumplieron los objetivos y tareas establecidos. Se establecieron los requerimientos incrementales para el producto en este sprint.

## Daily 27/05:

En la reunión diaria del 27/05
### Frontend:

Se discutió la incorporación de formularios reactivos de Registro y Login para la autenticación, así como formularios para la manipulación (Alta) de servicios/productos/suscripción, teniendo en cuenta las validaciones correspondientes.
Se mencionó la necesidad de diseñar los formularios utilizando input types adecuados para cada tipo de dato, siguiendo la documentación de MDN Web Docs (https://developer.mozilla.org/es/docs/Web/HTML/Element/input).
Se acordó que los formularios deben proporcionar mensajes personalizados para informar al usuario sobre las validaciones.
Se destacó la importancia de respetar los colores semánticos propuestos por Bootstrap, como se indica en la documentación (https://getbootstrap.com/docs/5.0/utilities/borders/).
### Backend:

Se definió la necesidad de establecer la API Rest y los endpoints requeridos para las funcionalidades específicas del sprint:
Registro de usuarios.
Login de usuarios.
Registro/Alta de al menos 3 productos/servicios/suscripciones desde el panel de control del rol de Administrador.
Implementación del tablero de control (Dashboard) con los módulos previstos en la maquetación del Frontend según el proyecto.
Se acordó que el rol de Administrador debe tener acceso a la lista de usuarios registrados y al listado de productos/servicios/suscripciones correspondientes.
Se mencionó que el rol de Usuario registrado solo debe poder acceder a su propio Dashboard para editar su perfil.
Se estableció que los datos se almacenarán en una base de datos MySQL y serán consumidos desde allí.
## Review 04/06:

En la reunión de revisión del 04/06, se evaluó el avance del Sprint 3 y se verificó si se cumplieron los objetivos y tareas establecidos. Se revisaron las funcionalidades implementadas en el frontend y en el backend, y se realizó una demostración de su funcionamiento.

## Retrospective 04/06:

En la retrospectiva del 04/06, se identificaron los aspectos que salieron bien y los que pueden mejorar, así como se estableció un plan de acción:

## Qué salió bien:

Implementación exitosa de la lógica de negocio para el registro de usuarios, login y registro/alta de productos/servicios/suscripciones.
Realización de pruebas unitarias para garantizar el correcto funcionamiento del backend.
## Qué se puede mejorar:

Refinar y optimizar el código del backend para mejorar la eficiencia y el rendimiento.
## Plan de acción:

Realizar revisiones de código para identificar posibles áreas de mejora y optimización.
Realizar pruebas de carga y rendimiento para evaluar el desempeño del backend y realizar ajustes si es necesario.
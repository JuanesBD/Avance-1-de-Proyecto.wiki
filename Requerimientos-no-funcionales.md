# 3. Requerimientos No Funcionales

Los siguientes requerimientos están ordenados por prioridad y clasificados
según el atributo de calidad al que responden.

| ID | Requerimiento | Atributo de calidad | Prioridad |
|------|---------------|---------------------|-----------|
| RNF01 | El acceso al sistema debe realizarse mediante autenticación con correo y contraseña, y las contraseñas deben almacenarse cifradas. | Seguridad | Alta |
| RNF02 | El sistema debe restringir cada función según el rol del usuario (Trabajador, Profesional SST, Coordinador, Administrador). | Seguridad | Alta |
| RNF03 | El sistema debe conservar la trazabilidad de los cambios de estado de cada evento para fines de auditoría. | Seguridad / Auditabilidad | Alta |
| RNF04 | Las páginas principales deben cargar en menos de 3 segundos bajo condiciones normales de operación. | Rendimiento (Eficiencia) | Alta |
| RNF05 | El sistema debe estar disponible al menos el 99% del tiempo durante el horario laboral. | Disponibilidad | Alta |
| RNF06 | La interfaz debe ser intuitiva, de modo que un trabajador pueda reportar un evento sin capacitación previa. | Usabilidad | Alta |
| RNF07 | La interfaz debe ser responsive y adaptarse a pantallas de escritorio y móvil. | Usabilidad / Portabilidad | Media |
| RNF08 | La evidencia adjunta (imágenes y PDF) debe validarse en formato y tamaño antes de almacenarse. | Fiabilidad | Media |
| RNF09 | El código debe organizarse en módulos separados (autenticación, reportes, investigación) para facilitar el mantenimiento. | Mantenibilidad | Media |
| RNF10 | El sistema debe ser compatible con los navegadores web modernos (Chrome, Firefox, Edge). | Compatibilidad / Portabilidad | Media |
| RNF11 | El sistema debe soportar al menos 50 usuarios concurrentes sin degradar el rendimiento. | Escalabilidad | Baja |
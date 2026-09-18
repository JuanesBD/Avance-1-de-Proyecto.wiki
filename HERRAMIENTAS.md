# 4. Herramientas

Tecnologías seleccionadas para el desarrollo del sistema web de gestión de
accidentes e incidentes laborales (ARL). La aplicación es una **página web**
(no una app móvil ni de escritorio).

| Capa | Tecnología | ¿Por qué se eligió? |
|------|-----------|---------------------|
| **Frontend** | HTML5, CSS3, JavaScript | Base estándar de toda página web; permiten construir la interfaz y la interacción del usuario. |
| **Frontend (framework CSS)** | Bootstrap | Acelera el diseño de una interfaz responsive y consistente sin escribir CSS desde cero; se adapta a escritorio y móvil (RNF07). |
| **Backend / API** | Java + Spring Boot | El equipo ya domina Java; Spring Boot facilita crear la API, y Spring Security gestiona la autenticación y los permisos por rol (4 roles del sistema). |
| **Acceso a datos** | Spring Data MongoDB | Conecta Spring Boot con MongoDB de forma sencilla, mapeando documentos a objetos Java sin escribir consultas manuales. |
| **Base de datos** | MongoDB (NoSQL) | Base de datos no relacional orientada a documentos; permite embeber evaluación, medidas y evidencias dentro del reporte, reflejando la estructura real del evento. |
| **Servicio de BD** | MongoDB Atlas | Hosting en la nube de MongoDB; evita instalar y mantener un servidor de base de datos propio. |
| **Despliegue (Front + Back)** | Render / Railway | Plataformas cloud que permiten publicar la aplicación web de forma gratuita o de bajo costo. |
| **Control de versiones** | Git + GitHub | Gestión del código fuente, trabajo colaborativo y documentación del proyecto en el wiki. |
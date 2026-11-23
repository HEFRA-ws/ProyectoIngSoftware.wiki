# 4. Herramientas

Tecnologías seleccionadas para el desarrollo del sistema web de gestión de
accidentes e incidentes laborales (SST). La aplicación es una **página web**
(no una app móvil ni de escritorio).

| Capa | Tecnología | ¿Por qué se eligió? |
|------|-----------|---------------------|
| **Frontend** | HTML5, CSS3, JavaScript | Base estándar de toda página web; permiten construir la interfaz y la interacción del usuario. |
| **Frontend (framework CSS)** | Bootstrap | Acelera el diseño de una interfaz responsive y consistente sin escribir CSS desde cero; se adapta a escritorio y móvil (RNF07). |
| **Backend / API** | Node.js 24 y Express 5 | JavaScript en servidor, rutas REST y comprobación de sesión y permisos. |
| **Acceso a datos** | Controlador oficial de MongoDB para Node.js | Consultas, índices y actualizaciones de documentos desde la API. |
| **Base de datos** | MongoDB (NoSQL) | Base de datos no relacional orientada a documentos; permite embeber evaluación, medidas y evidencias dentro del reporte, reflejando la estructura real del evento. |
| **Servicio de BD** | MongoDB Atlas | Hosting en la nube de MongoDB; evita instalar y mantener un servidor de base de datos propio. |
| **Despliegue (Front + Back)** | Render | Servicio web Node.js con HTTPS y variables privadas. |
| **Control de versiones** | Git + GitHub | Gestión del código fuente, trabajo colaborativo y documentación del proyecto en el wiki. |
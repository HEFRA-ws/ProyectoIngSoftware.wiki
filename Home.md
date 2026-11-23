# Vigía SST

> **Versión final 1.0** · [🌐 App desplegada](https://vigia-sst-io46.onrender.com) (Render + MongoDB Atlas) · [Repositorio](https://github.com/HEFRA-ws/ProyectoIngSoftware) · [Guía de instalación](https://github.com/HEFRA-ws/ProyectoIngSoftware#gu%C3%ADa-de-instalaci%C3%B3n-en-un-computador-nuevo)

Aplicación web académica para registrar accidentes e incidentes laborales, verificar los eventos y elaborar un informe interno independiente del accidente.

## Problema y usuarios

Centralizar la declaración inicial, la evidencia y la investigación para facilitar el seguimiento. Solo el trabajador registra eventos y adjunta evidencia a sus casos abiertos. SST verifica e investiga y elabora informes de accidentes. Coordinador y administrador consultan los eventos. SST y administrador responden quejas. La gestión de cuentas está pendiente.

## Documentación del proyecto

- [Historias de usuario completas](Historias-de-usuario).
- [Correcciones de la revisión del prototipo](Correcciones).
- [Arquitectura y API](Arquitectura).
- [Diagramas](Diagramas): clases, secuencias y entidad-relación.
- [Calidad y pruebas](Calidad).
- [Riesgos del software](Riesgos).
- [Sprints](Sprints).
- [Despliegue](Despliegue).
- [Gestión de configuración](GCS).

## Estado

Versión 1.0: evento e informe separados, verificación SST, acciones correctivas con seguimiento y cierre condicionado. El informe es una propuesta interna del proyecto, no FURAT ni envío a ARL. Los incidentes mantienen investigación.

Las observaciones docentes se recibieron durante la revisión del prototipo, sin entrega formal previa. Su alcance y las decisiones propuestas por el equipo están registrados en Correcciones.

Repositorio: https://github.com/HEFRA-ws/ProyectoIngSoftware. Referencia inicial: https://github.com/JuanesBD/Avance-1-de-Proyecto/wiki.

## Entrega final

[Enlaces y alcance de entrega](Entrega-Final) · [Diapositivas finales](https://github.com/HEFRA-ws/ProyectoIngSoftware/blob/main/docs/Presentacion-Final-Vigia-SST.pptx) · [GCS en PDF fuera de la wiki](https://github.com/HEFRA-ws/ProyectoIngSoftware/blob/main/docs/GCS.pdf).

La revisión final ejecuta 66 pruebas aisladas y 108 comprobaciones HTTP en producción, incluidas las rondas posteriores de redespliegue y precarga. El registro e inicio con Google están habilitados y se comprobaron en Render: [Google Auth](Google-Auth). Los resultados manuales del equipo y sus límites se conservan en [Calidad](Calidad).

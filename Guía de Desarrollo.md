# Guía de Contribución al Proyecto Odoo Ecuador

El objetivo de esta guía es brindar el soporte a desarrolladores del proyecto para que estén alineados con nuestras normatívas y estandares de desarrollo.

#### Cómo usar Github?
Para el desarrollo en github usamos ["Feature Branch Workflow"](https://www.atlassian.com/es/git/workflows#!workflow-feature-branch)
Los desarolladores "de confianza" (basado en el mérito dentro de la communidad) son los que obtienen acceso push al repositorio oficial y son los que organizan la integración del trabajo de los demás. En este caso ahora @ovnicraft, al hacer un pull request mencionarle usando @ y su nombre de usuario para que esté pendiente.

Para poder contribuir, utiliza por favor el ["Workflow Bifurcado"](https://www.atlassian.com/es/git/workflows#!workflow-forking) junto con ["Pull Requests"](https://www.atlassian.com/es/git/workflows#!pull-request)

Adicionalmente, aprender todo sobre ...
- [Git.](https://www.atlassian.com/es/git/)
- [Estilo de codigo pep8.](http://recursospython.com/pep8es.pdf) 
- [Travis-CI.](http://docs.travis-ci.com/user/getting-started/)

Travis-CI va verificar si el servidor puede ser construido (incluyendo pruebas pep8) en cada commit y en cada pull request.

Se recomienda seguir el Memento oficial publicado por Odoo en https://www.odoo.com/files/memento/OpenERP_Technical_Memento_v0.7.4.pdf.

#### Proceso de Revisión y Calidad del código:
- Siempre escribir Pruebas Unitarias para cada módulo.
- Asegurar que no hay errores en el servidor de integración continua(TravisCI).
- Discusión sobre un pull request y aplicación de "labels" indicativos.
- Cuando todos hayamos comentado y estemos de acuerdo con tu pull-request, incorporamos tu código en la localización oficial!

Happy Hacking a todos :)!!
Para las pruebas unitarias Odoo usa la libería [unittest2](https://pypi.python.org/pypi/unittest2)

Cómo escribir una prueba unitaria
---------------------------------

Para escribir las pruebas unitarias es necesario seguir los siguientes pasos:

El módulo a probarse debe contener el paquete `tests`, de la siguiente forma:

<pre>
## Sólo se muestra estructura para pruebas

mi_modulo
├── mi_modulo/__init__.py
├── mi_modulo/__openerp__.py
├── mi_modulo/tests
├── mi_modulo/tests/__init__.py
├── mi_modulo/tests/mi_test.py
</pre>
Dentro de este paquete debemos importar todos los módulos de prueba.

el contenido para `mi_modulo/tests/__init__.py`

<pre lang="python">
from . import mi_test

fast_suite = [
    mi_test
]
</pre>

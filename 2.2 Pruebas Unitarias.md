Para las pruebas unitarias Odoo usa la libería [unittest2](https://pypi.python.org/pypi/unittest2) para información a detalle de la librería revisar su documentación.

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

Para el contenido de mi_test.py debe revisar la documentación de `unittest2` y las pruebas definidas en los módulos de este repositorio.

Así entonces podremos ejecutar las pruebas con el comando:

    $ ./openerp-server --addons-path=addons -d base_prueba -i mi_modulo --test-enable --log-level=test

Entonces tendremos en el output del sistema los resultados de las pruebas unitarias.
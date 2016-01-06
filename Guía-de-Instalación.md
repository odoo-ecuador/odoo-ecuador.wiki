Intro
-----
La forma mas común es seguir la [guía](https://www.odoo.com/documentation/8.0/setup/install.html) oficial de instalación de odoo pero **no olvidemos** que es una app python, lo que nos indica que debemos usar las mejores prácticas para ambientes de desarrollo.

Librerías base & headers para compilación
-----------------------------------------

Existen librerías básica a instalarse como `postgresl, libxml, libxslt, libpq-dev` que se deben instalar usando el manejador de paquetes, el ejemplo para ubuntu:

    $ sudo apt-get install postgresql libpq-dev libjpeg62-dev libpng++-dev python-dev libxml2-dev libxslt1-dev 

Importante instalar `pip`, nos facilitará la vida ! 
  
    $ sudo apt-get install python-pip

Virtualenv
----------
En la documentación de [virtualenv](http://virtualenv.readthedocs.org/en/latest/) se puede encontrar cómo usarlo a detalle, para acelerar el trabajo usamos [virtualenv-wrapper](http://virtualenvwrapper.readthedocs.org/en/latest/)

    $ sudo pip install virtualenvwrapper

Creación de ambiente de desarrollo
----------------------------------

Activamos virtualenv
    
    $ source /usr/local/bin/virtualenvwrapper.sh

Creamos un ambiente
<pre>
$ mkvirtualenv odoo8
New python executable in odoo7/bin/python
Installing setuptools, pip...done.
(odoo8) $ 
</pre>

Nos deja listo nuestro ambiente para instalar las librerías requeridas por odoo.

Instalación de librerías Python
-------------------------------

**Importante:** _las librerías son para la versión 8.0_

He publicado una [lista de librerías requeridas](https://gist.github.com/ovnicraft/11149797) para que `pip` haga el trabajo por mi, ejecutamos:

    (odoo7) $ pip install -r https://gist.githubusercontent.com/ovnicraft/11149797/raw/c883f4ebe2b2dc91d200b529fcd5db2c2bce6545/odoo_requirements.txt

Si no tenemos odoo en nuestro computador

    (odoo7 )$ git clone https://github.com/odoo/odoo.git
    (odoo7 )$ cd odoo
    (odoo7 )$ git checkout 7.0
    (odoo7 )$ ./openerp-server --addons-path=addons

Listo, revisamos `http://localhost:8069` y odoo esta corriendo en un ambiente aislado.
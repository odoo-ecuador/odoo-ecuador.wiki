Intro
-----
La forma mas común es seguir la [guía](https://www.odoo.com/documentation/8.0/setup/install.html) oficial de instalación de odoo pero **no olvidemos** que es una app python, lo que nos indica que debemos usar las mejores prácticas para ambientes de desarrollo.

Librerías base & headers para compilación
-----------------------------------------

Existen librerías básica a instalarse como `postgresl, libxml, libxslt, libpq-dev` que se deben instalar usando el manejador de paquetes, el ejemplo para ubuntu:

    $ sudo apt-get install postgresql libpq-dev libjpeg62-dev libpng++-dev python-dev libxml2-dev libxslt1-dev libsasl2-dev python-dev libldap2-dev libssl-dev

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
New python executable in odoo8/bin/python
Installing setuptools, pip...done.
(odoo8) $ 
</pre>

Nos deja listo nuestro ambiente para instalar las librerías requeridas por odoo.

Instalación de librerías Python
-------------------------------

**Importante:** _las librerías son para la versión 8.0_

He publicado una [lista de librerías requeridas](https://raw.githubusercontent.com/odoo/odoo/8.0/requirements.txt) para que `pip` haga el trabajo por mi, ejecutamos:

    (odoo7) $ pip install -r https://raw.githubusercontent.com/odoo/odoo/8.0/requirements.txt

Si no tenemos odoo en nuestro computador

    (odoo8 )$ git clone https://github.com/odoo/odoo.git
    (odoo8 )$ cd odoo
    (odoo8 )$ git checkout 8.0
    (odoo8 )$ ./openerp-server --addons-path=addons

Listo, revisamos `http://localhost:8069` y odoo esta corriendo en un ambiente aislado.
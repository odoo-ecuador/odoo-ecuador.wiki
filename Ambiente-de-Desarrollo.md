Intro
-----
La forma mas común es seguir la [guía](https://doc.openerp.com/install/linux/server/) oficial de instalación de odoo pero `no olvidemos` que es una app python, lo que nos indica que debemos usar las mejores prácticas para ambientes de desarrollo.

Librerías base & headers para compilación
-----------------------------------------

Existen librerías básica a instalarse como `postgresl, libxml, libxslt, libpq-dev` que se deben instalar usando el manejador de paquetes, el ejemplo para ubuntu:

    $ sudo apt-get install postgresql libpq-dev libjpeg62-dev libpng++-dev python-dev libxml2-dev libxslt1-dev 

Importante instalar `pip`, nos facilitará la vida ! 
  
    $ sudo apt-get install python-pip

Virtualenv
----------

[Virtualenv](http://virtualenv.readthedocs.org/en/latest/) es la herramienta más utiliza para sandboxing de aplicaciones python, esto nos permite aislar las librerías y versiones para cada uno de los ambientes de desarrollos utilizados en un mismo computador.

    $ sudo pip install virtualenv

En la documentación de [virtualenv](http://virtualenv.readthedocs.org/en/latest/) se puede encontrar cómo usarlo a detalle, para acelerar el trabajo usamos [virtualenv-wrapper](http://virtualenvwrapper.readthedocs.org/en/latest/)

    $ pip install virtualenvwrapper
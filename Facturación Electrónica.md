# Especificación Técnica
## Introducción

Este documento pretende describir las especificaciones técnicas para la generación de comprobantes electrónicos en Odoo para Ecuador.

La institución que define esta especificaciones es el [Servicio de Rentas Internas](www.sri.gob.ec) en su página web de [facturación electrónica](http://www.sri.gob.ec/web/10138/10109) tiene todas las publicaciones de ley así como las especificaciones técnicas actualizadas.

La última versión de especificación para comprobantes electrónicos publicada a la fecha de creación de esta wiki es la [1.7](http://www.sri.gob.ec/DocumentosAlfrescoPortlet/descargar/ddc0abea-c201-423f-a0e1-9c3f7f0acec8/FICHA+TECNICA+COMPROBANTES+ELECTR_NICOS+versi_n+1.7+07102014.pdf) vigente desde octubre de 2014.

El documento de referencia de especificación es transcrito aquí, se omiten las referencias legales y procesos de solicitud.

## Lecturas Importantes

 * Infraestructura de clave púlbica: [PKI](http://es.wikipedia.org/wiki/Infraestructura_de_clave_p%C3%BAblica)
 * Que son los [Comprobantes electrónicos](http://www.sri.gob.ec/web/10138/10109)
 * [Requisitos](http://www.sri.gob.ec/web/10138/10111) para emitir Comprobantes Electrónicos
 * [Herramienta](http://www.sri.gob.ec/web/10138/10117) del SRI para generar y firmar Comprobantes Electrónicos
 * Tipos y costos de firma electrónica en el [Banco Central del Ecuador](https://www.eci.bce.ec/preguntas-frecuentes#17)


# Tabla de contenidos

## Consideraciones Generales

Las siguientes especificaciones operativas y técnicas se enmarcan a las siguientes descripciones:

* Solicitud de Certificación de Emisión de Comprobantes Electrónicos y Claves para uso en emisión normal (en ambiente de pruebas y en producción);
* Lineamientos en la parametrización de aplicativos del sujeto pasivo (Estándar en Firmas Electrónicas);
* Servicios Expuestos a través de WEB Services, Conexiones con el Internet para la autorización en línea de comprobantes electrónicos;
* Uso de la Herramienta para generar, firmar y solicitar autorización de los comprobantes electrónicos, que va a poner a disposición el Servicio de Rentas Internas (SRI) en el portal WEB Institucional;
* Esquemas XSD, formatos XML (generación individual y generación agrupados por lotes de comprobantes electrónicos para solicitar la autorización).

Los emisores de comprobantes firmados electrónicamente operarán con certificados digitales de firma electrónica adquiridos en cualquiera de las Entidades de Certificación autorizadas en el país.

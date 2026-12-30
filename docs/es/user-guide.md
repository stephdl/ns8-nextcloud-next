# Guía del usuario

[English](../user-guide.md) · [Français](../fr/user-guide.md) · **Español** · [Italiano](../it/user-guide.md) · [Deutsch](../de/user-guide.md)

Esta guía es para la persona que usa Nextcloud. Su administrador le da la dirección del
servidor, por ejemplo `https://cloud.example.org`, y su cuenta.

## Inicio de sesión

Abra la dirección en un navegador. Inicie sesión con su cuenta de empresa, la misma que usa
para el correo o para su ordenador:

- con Active Directory: su nombre de inicio de sesión (`john`) o `john@ad.example.org`
- con OpenLDAP: su nombre de inicio de sesión o su dirección de correo

Su administrador también puede haberle dado una cuenta local de Nextcloud, con su propia
contraseña.

Para cambiar su contraseña, pídaselo a su administrador: las contraseñas de la empresa no se
cambian en Nextcloud. Una cuenta local cambia su contraseña en
**Ajustes personales > Seguridad**.

## Cliente de escritorio

El cliente de escritorio mantiene una carpeta de su ordenador sincronizada con Nextcloud.

1. Descárguelo de [nextcloud.com/install](https://nextcloud.com/install/#install-clients) e
   instálelo.
2. Elija **Log in to your Nextcloud** (iniciar sesión en su Nextcloud) y escriba la dirección
   del servidor.
3. Se abre el navegador. Inicie sesión y permita el acceso.
4. Elija la carpeta local y qué sincronizar.

Para una cuenta grande, elija **Archivos virtuales** cuando el cliente lo ofrezca. Los archivos
aparecen entonces en la carpeta, pero solo se descargan cuando usted los abre.

## Aplicación móvil

Instale **Nextcloud** desde App Store o Google Play. Escriba la dirección del servidor, inicie
sesión en la página que se abre y permita el acceso. La aplicación puede subir sus fotos por sí
sola: active **Carga automática** en sus ajustes.

## Aplicaciones de calendario, contactos y correo

Cuando su administrador ha instalado las aplicaciones **Calendario** y **Contactos**, Nextcloud
los comparte mediante CalDAV y CardDAV. Abra **Calendario** o **Contactos** en la página web y
después los ajustes, abajo a la izquierda, para copiar la dirección de un calendario. La
mayoría de las aplicaciones solo necesitan la dirección del servidor y su cuenta.

Cuando la autenticación de dos factores está activada, estas aplicaciones no pueden pedir el
código. Cree una contraseña de app en
**Ajustes personales > Seguridad > Dispositivos y sesiones** y úsela en lugar de su
contraseña.

## Autenticación de dos factores

Un segundo factor protege su cuenta cuando su contraseña se filtra. Necesita una aplicación de
autenticación en su teléfono, como FreeOTP, Aegis o Google Authenticator.

1. Abra **Ajustes personales > Seguridad**.
2. Marque **Habilitar TOTP**.
3. Escanee el código QR con la aplicación.
4. Escriba el código de 6 dígitos que muestra la aplicación y después **Verificar**.
5. Genere los **códigos de respaldo** y guárdelos en un lugar seguro. Cada código le permite
   iniciar sesión una vez sin el teléfono.

Su administrador puede imponerlo: en ese caso, Nextcloud le pide que lo configure justo después
de la contraseña, en el siguiente inicio de sesión.

Si pierde su teléfono, inicie sesión con un código de respaldo y vuelva a configurar TOTP. Si
no tiene códigos de respaldo, pida a su administrador que lo restablezca.

## Compartir un archivo

Haga clic en el icono de compartir junto a un archivo o una carpeta. Escriba el nombre de un
compañero para compartirlo dentro de la empresa, o cree un enlace público para alguien de
fuera. Un enlace público puede tener una contraseña y una fecha de caducidad: use ambas para
todo lo que sea privado.

## Restaurar un archivo

Los archivos eliminados van a **Archivos eliminados**, abajo a la izquierda de la página
Archivos. Restáurelos desde allí. Un archivo que ha modificado conserva sus versiones
anteriores: abra sus detalles y después la pestaña **Versiones**.

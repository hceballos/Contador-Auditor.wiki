Welcome to the Contador-Auditor wiki!
![](https://raw.githubusercontent.com/hceballos/Contador-Auditor/master/Libro_mayor_a_base_de_datos/Portada.png)


¡Hola! Soy Héctor.

Soy Contador Auditor, y me encanta la música, el ajedrez, y más recientemente tengo una obsesión con el lenguaje de programación Python. Tanto es así que decidí iniciar un blog divertido para documentar mis aventuras explorando su utilidad en el mundo de la contabilidad.

Si eres un contador que nunca ha oído hablar de Python o si has oído hablar de él pero no lo has usado, este es el blog para ti. Te aliento a dejar comentarios y sugerencias sobre temas futuros para que podamos explorar Python juntos.

Envíame cualquier idea que tengas a ceballosaviles@gmail.com.

Las publicaciones estarán en mi [Github] https://github.com/hceballos, en una de las siguientes categorías:

• Contador Auditor.
• Control de Gestión.
• Análisis de Datos.
Siéntete libre de descargar y utilizar mi contenido.

Saludos, 

Héctor Ceballos Avilés
------------------------------------------------------------------------------------------------------------------
Sin vueltas, vamos al grano.


<h3>¿QUÉ se quiere hacer?</h3>
Vamos a leer el libro mayor contable en formato .csv y luego haremos una base de datos con esa información.

<h3>¿POR QUÉ se quiere hacer?</h3>
Es Compacto : Ahorramos tener varios archivos con información dispersa.

Es Rápido : Python puede obtener y modificar datos con mucha mayor velocidad que otros formatos de archivo. Así es posible satisfacer con rapidez consultas particulares del momento, sin necesidad de búsquedas visuales o procesos que requieren mucho tiempo.

Es menos laborioso : Las tareas mecánicas siempre serán mejor realizadas por las máquinas.

Es Actual : Se dispone en cualquier momento de información precisa y al día.

Cómodo : Al tener la información en un mismo sitio, ahorraremos tiempo y trabajo.

<h3>¿PARA QUÉ se quiere hacer?</h3>
Para realizar consultas de información (mostrar, insertar, actualizar y borrar datos).

<h3>¿CUÁNTO se quiere hacer?</h3>
METAS
1) Reemplazar los procesos altamente manuales que muchas personas usan para manipular datos en Excel y/o Access.
2) Potenciar el rendimiento en el análisis de información.

<h3>¿CÓMO se va hacer?</h3>
1) Importación de módulo sqlite3.
2) Lectura de libro mayor en formato .csv (Aproximadamente 14.000 registros en menos de 2 segundos).
3) Crear una base de datos.
4) Crear una tabla en la base de datos.
5) Limpiar de información innecesaria (Líneas en blanco), usando expresiones regulares.
6) Dar nuevo formato a columna Fecha (Año-Mes-Día), usando expresiones regulares.
7) Normalizar información, transformando caracteres especiales, usando expresiones regulares.
8) Insertar los registros leídos de Libro mayor a la base de datos.
9) Confirmar la creación de una base de datos ("fichero".db), con toda la información del libro mayor.

<h3>¿A QUIÉNES va dirigido?</h3>
Esta guía está dirigida a todos aquellos contadores y profesionales en general que buscan ampliar sus conocimientos sobre el manejo de grandes volúmenes de información, generar información util y aumentar el rendimiento del trabajo diario.

Código Completo:
El código tambien está disponible en mi Github (https://github.com/hceballos/Contador-Auditor)
Siéntete libre de descargar y utilizar mi contenido.



#!/usr/bin/python
# -*- coding: utf-8 -*-
import codecs
# 1) Importacion de módulo sqlite3.
import sqlite3
import re

class InputCCostos():
    #4) Crear una tabla en la base de datos.
    TABLE_NAME = 'MovimientosTabla'

    TABLE_COLUMN_CUENTA = "CUENTA"
    TABLE_COLUMN_FECHA = "FECHA"
    TABLE_COLUMN_N_COMPROBANTE = "N_COMPROBANTE"
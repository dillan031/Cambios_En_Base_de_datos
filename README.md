Nombre de base de datos:REGISTROS_SANITARIOS_DE_DISPOSITIVOS_MEDICOS_Y_OTRAS_TECNOLOGÍAS_20250923
Autor de cambios: Dillan Steven Sandoval Garcia

Cambios principales

FECHA_VENCIMIENTO

La variable FECHA_VENCIMIENTO fue separada por cuatro diferentes columnas DIA_VENCIMIENTO,MES_VENCIMIENTO,AÑO_VENCIMIENTO
y HORA_VENCIMIENTO, en cada una de estas se encuentran las variables transformadas de la fecha de vencimiento de los
medicamentos adentro de la base de datos, aparte la columna MES_VENCIMIENTO fue cambiada para tener sus registros en 
un formato de texto en vez de uno de numeros a continuación se expresa cada cambio adecuadamente:

1 > Enero
2 > Febrero
3 > Marzo 
4 > Abril
5 > Mayo
6 > Junio
7 > Julio
8 > Agosto
9 > Septiembre
10 > Octubre
11 > Noviembre
12 > Diciembre

Este cambio fue realizado debido a al separar la variable un formato numerico describiendo los meses se veia como algo
que se pudiera mal interpretar al manejar cada valor de la fecha como algo numerico, su cambio busca mayor claridad,
sobretodo en el desarrollo de el grafico estadistico.

NIVEL_RIESGO

La variable NIVEL_RIESGO era definida por medio de diferentes letras que reflejaban numero romanos y letras al lado 
que dividia cada tipo de riesgo, el cambio que se hizo en esta columna es que sea lejible de mejor manera a la hora
de interpretar los registros, dirigiendose por un camino hibrido en el que se utilizan letras y numeros adecuadamente
para evitar malentendidos, a continuacion se expresa el cambio de mejor manera:

I > 1
II > 2
III > 3
IIa > 2A
IIb > 2B

Cambios sobre archivos vacios

En algunos registros de la base de datos se pueden ver varios espacios vacios o sin llenar que a la hora de interpretar
los diferentes datos puede llevar a confusiones o errores no deseado a continuacion se describiran los cambios realizados
en los espacios vacios de algunas columnas buscanso mas claridad

PRESENTACION_COMERCIAL

vacio > No Aplica

VIDA_UTIL

vacio > Sin Fecha De Vencimiento Especifica

USOS

vacio > Usos No Describidos

OBSERVACIONES

vacio > Sin Observaciones

CIUDAD_TITULAR

vacio > Ciudad Titular No Suministrada
                                  

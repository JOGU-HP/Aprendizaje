Durante el tiempo que he estado estudiando por mi cuenta para convertirme en analista de seguridad SOC Analyst, me he percatado que esta rama de la ciberseguridad es una de las mas importantes y basicas en todo profesional de Ciberseguridad, antes de poder explotar aplicaciones web, aplicaciones en celulares o realizar auditorias en infraestructura, es necesario entender como funciona todo desde adentro.

Lo principal que he aprendido es sobre logs

Los logs son archivos que el sistema Linux guarda cuando se realiza una accion dentro del sistema o servidor, principalmente comandos, servicios o aplicaciones, si se intento subir privilegios en el sistema o si simplemente para revisar el rendimiento del sistema, es una de las herramientas nativas en Linux que ayudan demasiado al momento de realizar auditorias en el sistema.

Realmente no me he convertido en un experto en leer logs, pero espero poder tener bien sentadas las bases de los logs para poder analizarlos a mayor profundidad en mi camino a ser analista de seguridad.

Wireshak

Wireshark es una de las herramientas mas importantes no solo para los pentesters, sino para los analistas de seguridad, wireshark registra el comportamiento de la red en un servidor, todo el trafico que ocurre dentro de un servidor o una red wireshark lo registra y lo guarda para poder realizar auditorias o revisar que esta pasando detras de todo, lo principal en todo esto, es que wireshark puede usarse para encontrar usuarios que subieron una web shell por ejemplo, con que usuario ingrso al servidor, con que usuario obtuvo privilegios de root y cuando escribio su primer comando, ademas de poder visualizar versiones del servidor al que ataco, es como ver por dentro que paso solamente con una sintaxis que para alguien novato no es legible como lo esperaba, pero wireshark tiene filtros que pueden aplicarse para poder encontrar la informacion mas rapidamente en el servidor.

Comandos basicos

De nuevo, las bases en linux, algunos comandos nuevos aprendidos fueron lsof y tail, especificamente para los procesos relacionados en logs

Tail muestra si un archivo o programa esta escribiendo en logs recurrentemente

lsof sirve para ver la informacion de un archivo, donde se observa el nombre, peso y el PID del proceso que se esta ejecutando, lo principal en todo esto, es aprender a termianr procesos sin que se deba eliminar el programa que esta ocasionando dichas escrituras en los logs.

Puede parecer poco el aprendizaje obtenido, pero es un gran avance para alguien que no puede estudiar todo el dia debido a la escuela, sin embargo se espera tener las bases solidas para mas adelante poder obtener una oportunidad en ser analista de soc.

# Tarea evaluable · Puesta en servicio de una VM Alpine

**1.º de SMR · Sistemas Operativos Monopuesto · Tema 8**  
**Trabajo individual · 60 minutos · Calificación sobre 10**  
**Entorno:** Alpine Linux instalado en VirtualBox sobre Windows 11.

El aula va a entregar su VM al siguiente grupo. Tu encargo es comprobar si cumple el perfil del aula, diagnosticar una incidencia de arranque y demostrar que conserva los archivos al reiniciar.

## 1. Comprueba los recursos de la VM · 12 min · 2 puntos

En VirtualBox, registra la RAM asignada, el número de CPU virtuales y la capacidad del disco virtual. En Alpine, ejecuta:

~~~sh
uname -m
grep '^MemTotal:' /proc/meminfo
grep -c '^processor' /proc/cpuinfo
~~~

El perfil de esta tarea exige al menos **1 GiB de RAM asignada, 1 CPU virtual y 8 GiB de capacidad del disco virtual**. Indica si tu VM cumple cada requisito y emite un dictamen global. Explica por qué la RAM asignada puede diferir de la que muestra Alpine. Continúa con la configuración que tienes aunque algún requisito no se cumpla.

## 2. Diagnostica la incidencia de arranque · 13 min · 2,5 puntos

Consulta **Configuración → Almacenamiento** y comprueba qué disco virtual está conectado y si hay una ISO en la unidad óptica. En **Sistema → Placa base**, registra el modo de firmware y el orden de arranque si aparece disponible.

**Incidencia simulada:** tras instalar Alpine, un compañero enciende su VM y vuelve al entorno de la ISO. El disco virtual sigue conectado. Propón una causa, una corrección concreta y una comprobación posterior que permita saber si ha arrancado el Alpine instalado. Aplica tu diagnóstico por escrito y mantén la configuración de tu VM durante la prueba.

## 3. Identifica el almacenamiento y comprueba la persistencia · 20 min · 3,5 puntos

~~~sh
cat /proc/partitions
awk '$2 == "/" {print "Origen:", $1, "| Montaje:", $2, "| Formato:", $3}' /proc/mounts
df -h /
df -h "$HOME"
~~~

Registra el origen, el punto de montaje, el formato y el espacio disponible de `/`. Identifica el disco y las particiones observados, si los hay. Explica si `/` y tu carpeta personal residen en el mismo sistema de archivos. Si encuentras un origen inesperado como `overlay` o `tmpfs`, registra lo observado y justifica qué puedes deducir de tus salidas.

Sustituye `TU_CODIGO` por tu identificador de aula. Crea el testigo y copia la fecha y hora que muestra `cat`:

~~~sh
mkdir -p "$HOME/practica-tema8"
date > "$HOME/practica-tema8/testigo-TU_CODIGO.txt"
cat "$HOME/practica-tema8/testigo-TU_CODIGO.txt"
~~~

Reinicia Alpine normalmente y entra con el mismo usuario. Si necesitas permisos para reiniciar, pide ayuda al profesor. Ejecuta de nuevo **solo la línea de `cat`**, compara el resultado con el inicial y documenta si los datos se han conservado.

## 4. Decide cómo trasladar un archivo · 8 min · 2 puntos

En Windows, consulta **Explorador de archivos → Este equipo → C: → Propiedades**. Registra el formato de `C:` y compáralo con el que observaste en `/`. Explica qué representa cada uno en tu entorno de trabajo.

Tienes que trasladar un archivo de **6 GiB** con un USB entre dos equipos compatibles con exFAT. Elige entre FAT32 y exFAT y justifica la elección a partir del tamaño de **un archivo individual**. Entrega la decisión por escrito.

## Entrega · 7 min

Presenta un parte técnico con cuatro apartados, uno por tarea. Incluye los datos, el diagnóstico y tus conclusiones. Adjunta dos capturas: una de Almacenamiento en VirtualBox y otra del resultado de `cat` tras reiniciar. Puedes incluir las salidas relevantes como texto en el parte. Añade tu identificador de aula.

| Apartado | Puntos |
|---|---:|
| Recursos y dictamen | 2,00 |
| Diagnóstico de arranque | 2,50 |
| Almacenamiento y persistencia | 3,50 |
| Comparación y elección de formato | 2,00 |
| **Total** | **10,00** |

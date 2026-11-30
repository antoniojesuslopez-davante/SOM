# Práctica 8 · ¿Desde dónde arranca Alpine?

**1.º de SMR · Sistemas Operativos Monopuesto · 60 minutos**  
**Entorno:** Alpine Linux instalado en VirtualBox sobre Windows 11. Trabajo individual.

El aula va a reutilizar sus máquinas virtuales para el siguiente grupo. Antes de entregar la tuya, comprueba qué recursos recibe, desde dónde arranca y dónde guarda sus archivos. Recoge tus conclusiones en un parte técnico de una página.

## 1. Comprueba si la VM cumple el perfil del aula · 12 min

En VirtualBox, localiza la RAM asignada, el número de procesadores virtuales y el tamaño del disco virtual. Después, entra en Alpine y ejecuta:

```sh
uname -m
grep '^MemTotal:' /proc/meminfo
grep -c '^processor' /proc/cpuinfo
```

Compara tu VM con el perfil de referencia de la práctica: **1 GiB de RAM asignada, 1 CPU virtual y 8 GiB de disco virtual**. Anota si cumple cada criterio. Si alguno no se cumple, registra el dato y continúa con la configuración actual.

**Pregunta:** si VirtualBox indica 1024 MiB y Alpine muestra algo menos de memoria, ¿qué está midiendo cada herramienta?

## 2. Averigua desde dónde arranca · 13 min

1. En **Configuración → Almacenamiento** de VirtualBox, localiza el disco virtual y comprueba si la unidad óptica está vacía o contiene una ISO.
2. En **Sistema → Placa base**, observa el orden de arranque si está disponible. Si la VM usa EFI y el orden aparece deshabilitado, anota el modo de firmware y continúa.
3. Durante la demostración, observa el caso de una VM que vuelve al entorno de instalación. Si no hay una ISO disponible, analiza el caso a partir de la configuración de tu VM.

**Pregunta:** ¿qué revisarías primero si, tras instalar Alpine, el siguiente encendido volviera a llevarte al instalador? Indica qué ajuste comprobarías y qué resultado esperas tras corregirlo.

## 3. Sigue el rastro de un fichero hasta el disco · 17 min

En Alpine, ejecuta:

```sh
cat /proc/partitions
awk '$2 == "/" {print "Origen:", $1, "| Montaje:", $2, "| Formato:", $3}' /proc/mounts
df -h /
```

Anota el **origen**, el **punto de montaje**, el **formato** y el **espacio disponible** de `/`. En `/proc/partitions`, distingue el nombre de un disco del de sus particiones. Si el origen de `/` aparece como `overlay` o `tmpfs`, anota el dato y coméntalo con el profesor.

Crea un fichero testigo en tu carpeta personal. Sustituye `TU_CODIGO` por el identificador que indique el profesor.

```sh
mkdir -p "$HOME/practica-tema8"
date > "$HOME/practica-tema8/testigo-TU_CODIGO.txt"
cat "$HOME/practica-tema8/testigo-TU_CODIGO.txt"
df -h "$HOME"
```

Anota la fecha y la hora. Reinicia Alpine desde el menú del sistema o con ayuda del profesor si tu cuenta requiere permisos. Vuelve a iniciar sesión con el mismo usuario y ejecuta **solo** el comando `cat` sobre el mismo fichero.

**Evidencia:** anota si aparece la misma fecha y hora. Compara las salidas de `df -h "$HOME"` y `df -h /` y explica si tu carpeta personal y `/` están en el mismo sistema de archivos.

## 4. Elige un formato para compartir archivos · 8 min

En Windows 11, abre **Explorador de archivos → Este equipo → C: → Propiedades**. Anota el sistema de archivos y compáralo con el que detectaste en `/`.

El centro quiere pasar un archivo de **6 GiB** en un USB entre equipos que admiten exFAT. ¿Qué elegirías entre FAT32 y exFAT? Justifica tu decisión en una frase. Haz la elección por escrito, sin formatear ninguna unidad.

## Entrega · 5 min

Presenta un **parte técnico de una página** con:

- El inventario de la VM y tu valoración del perfil del aula.
- El diagnóstico de la incidencia de arranque.
- Los datos de `/` y el resultado de la comprobación del fichero testigo.
- Los formatos que has observado en Windows y Alpine, y tu elección para el USB.
- Hasta dos evidencias: una de VirtualBox y otra de la terminal tras reiniciar.

**Pregunta de salida:** ¿qué diferencia hay entre el disco virtual, una partición y `/`? Usa los nombres que has visto en tu terminal.

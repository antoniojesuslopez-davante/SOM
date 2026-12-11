# Feria Linux · ¿A quién le recomendarías tu distribución?
**1.º SMR · Sistemas Operativos Monopuesto · Trabajo individual**

El centro quiere reutilizar varios ordenadores. Una alumna necesita preparar trabajos, la biblioteca quiere un puesto de consulta y el club de informática busca un escritorio para sus talleres. Elige a uno de esos clientes o propón otro. Tu encargo es instalar una distribución de Linux en VirtualBox y demostrar que arranca desde su disco virtual.

## Elige tu distribución
Consulta el [catálogo de distribuciones](CATALOGO.md). Podéis coincidir en la distribución y atender a clientes diferentes. Todas las opciones permiten obtener un 10. Usarás VirtualBox en Windows y trabajarás sobre un disco virtual nuevo.

## Los cuatro encargos

1. **Prepara la máquina virtual.** Indica quién usará el equipo y por qué has elegido esa edición de Linux. Descarga la ISO desde la web oficial. Consulta los requisitos y anota la RAM, las CPU y el tamaño del disco virtual que asignas. Crea la VM con red NAT y un disco virtual nuevo.
2. **Instala Linux.** Monta la ISO en la unidad óptica virtual y omite la instalación desatendida de VirtualBox. Arranca la VM y abre el instalador. Selecciona idioma, teclado y zona horaria. Antes de confirmar, comprueba que el disco seleccionado es el disco virtual nuevo y que su tamaño coincide con el que creaste. Crea tu usuario, anota el nombre del equipo y completa la instalación. Indica dos opciones que podrías dejar preparadas en una instalación desatendida.
3. **Comprueba que Linux funciona sin la ISO.** Al terminar, apaga la VM y retira la ISO de la unidad óptica virtual. Enciende la VM, entra con el usuario que creaste y abre tu carpeta personal. Crea allí un archivo llamado `prueba.txt` y escribe el nombre de tu distribución. Reinicia y vuelve a abrirlo. Si aparece el instalador, revisa si la ISO sigue montada. **Has terminado cuando puedes abrir tu archivo después de reiniciar con la unidad óptica vacía.**
4. **Actualiza Linux y documenta el resultado.** Abre el gestor de actualizaciones de tu distribución y busca actualizaciones. Si las hay, aplícalas y reinicia si el sistema lo solicita. Si ya está al día, guarda el mensaje que lo confirma. Si aparece un error, copia el mensaje y anota qué has probado. **Has terminado cuando tu manual muestra qué comprobaste y qué resultado obtuviste.**

## Qué entregar

Entrega **un manual individual** en Markdown o PDF y **las diapositivas** de tu exposición. Conserva la VM para la demostración. Si entregas Markdown, adjunta las imágenes con rutas relativas.

Organiza el manual en el mismo orden en que trabajaste. Incluye la fuente de la ISO y de los requisitos, los recursos de la VM, las opciones del instalador y el resultado de los encargos 3 y 4. Añade cinco capturas propias:

1. Configuración de la VM con los recursos asignados.
2. Disco virtual seleccionado en el instalador, antes de confirmar.
3. Escritorio instalado con la unidad óptica vacía visible en el menú de dispositivos de VirtualBox.
4. Archivo `prueba.txt` abierto después del reinicio.
5. Resultado de la búsqueda o instalación de actualizaciones.

Escribe debajo de cada captura una frase que explique qué se comprueba. Oculta contraseñas y datos personales.

## Qué exponer ante la clase

Dispones de tres minutos para presentar tu instalación y de un minuto para responder a una pregunta técnica. Usa tus diapositivas para identificar la distribución y explicar una decisión con una captura propia. Después, enseña la unidad óptica vacía y abre el archivo que conservaste tras reiniciar. Termina indicando si había actualizaciones y qué hiciste. Si falla la demostración en directo, explica esas comprobaciones con tus capturas.

## Cómo se puntúa

| Criterio | Puntos |
|---|---:|
| Elección de la distribución y preparación de la VM | 1,5 |
| Instalación guiada y decisiones del instalador | 3 |
| Arranque sin ISO y archivo conservado tras reiniciar | 2 |
| Comprobación y aplicación de actualizaciones | 1 |
| Manual con pasos y capturas comentadas | 1,5 |
| Diapositivas con una decisión justificada | 0,5 |
| Exposición, demostración y respuesta técnica | 0,5 |
| **Total** | **10** |

El funcionamiento de este guión de postinstalación se contenctra en un fichero principal, el cual llevarán a cabo tres tareas principales:

- *Comprobación del usuario*. Si el usuario que ejecute el guión es el superusuario (*root*), se termina el proceso.
- *Actualización de los repositorios*. Se actualizan los repositorios locales con los remotos.
- *Ejecución de módulos*. Cada módulo configura una faceta distinta del sistema.

# Módulos
Hasta el momento actual, los siguientes módulos están implementados:

- *Requisitos*
- *Dotfiles*
- *Shell*
- *Bluetooth*

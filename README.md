# guia-linux-mint-xfce-virtualbox

# Cómo instalar Linux Mint Xfce en VirtualBox

Esta guía explica cómo crear una máquina virtual e instalar **Linux Mint Xfce** desde cero en un equipo con Windows 11 Pro. Sirve para practicar Linux sin modificar las particiones físicas del PC.

## Requisitos

- [VirtualBox para Windows](https://www.virtualbox.org/wiki/Downloads).
- [ISO de Linux Mint, edición Xfce](https://linuxmint.com/download.php).
- Configuración propuesta: **4 GB de RAM, 2 CPU virtuales y 30 GB de disco virtual dinámico**.
- Espacio libre en `D:` para guardar los archivos de la máquina.

## Instalación paso a paso

1. Crea la carpeta `D:\MaquinasVirtuales`. En VirtualBox, pulsa **Nueva**, nombra la máquina `LinuxMint` y elige `D:\MaquinasVirtuales` como carpeta. VirtualBox guardará la VM en `D:\MaquinasVirtuales\LinuxMint`.
2. Selecciona la ISO de Mint Xfce y elige la instalación manual: desactiva la instalación automática o marca **Omitir instalación desatendida**, según lo que muestre tu versión de VirtualBox. 

   ![Creación de la máquina virtual en VirtualBox](Instalación-mv.png)
    
4. Asigna **4096 MB de RAM y 2 CPU**. Crea un disco virtual **VDI dinámico de 30 GB**, sin conectar ningún disco físico. Revisa la configuración antes de iniciar la VM.
 
   ![Configuración de RAM, CPU y disco virtual en VirtualBox](Configuracion-mv.png)

5. Pulsa siguiente. Saldrá una ventana con el resumen de la configuración. Asegurate que es correcto y pulsa terminar:
 
   ![Resumen de la configuracion en VirtualBox](resumen-config-mv.png)   

6. Inicia la máquina y elige **Iniciar**. Se abrirá un escritorio temporal desde la ISO. Haz doble clic en la segunda opción: **Start Linux Mint (in compatibility mode)**, y espera que se cargue Mint.

   ![Menu de arranque Mint en VirtualBox](Menu-arranque-mint-mv.png)
   ![Inicio Linux Mint](inicio-mint-mv.png)
   
8. Haz doble clic en el icono **Install Linux Mint**. Se abrira el asistente de instalación de Mint. Selecciona el idioma, la distribución de teclado y pulsa **Continuar**.
10. Selecciona **Borrar disco e instalar Linux Mint** solo después de comprobar que estás dentro de VirtualBox y que el único disco conectado a la VM es el VDI nuevo de 30 GB. El instalador formateará ese archivo de disco virtual, no los discos físicos del PC. Tranquilo, borrara e instalará Mint en el disco duro virtual de VirtualBox. Pulsa **Instalar Ahora** y **Continuar** en la siguiente ventana. 

   ![Borrar disco e instalar mint](instalar-ahora_mv.png)
   ![continuar-instalacion-mint-mv](continuar_instalacion_mint_mv.png)

12. Continuar la instalación elijiendo ubicación y creando usuario y contraseña. 
    
   ![usuario-contraseña-mv](usuario-mv.png)

13. Deja que termine la instalación. Reinicia y si te pide retirar el medio de instalación, expulsa la ISO de la unidad óptica virtual y pulsa **Intro**. Para expulsar la ISO, pulsa en Dispositivos>Unidades óptica>Remove Disk from Virtual Drive.
  
   ![reinicio-mv](reinicio-mv.png)

14. Ya está creada la máquina virtual con Linux Mint Xfce instalado.

   ![bienvenida-mint-mv](bienvenida-mint-mv.png)

## Problemas habituales

- **No aparece el instalador:** revisa en **Configuración → Almacenamiento** que la ISO esté montada en la unidad óptica de la MV.
    ![no-aparece-instalador-mv](no-aparece-instalador-mv.png)
  
- **Al reiniciar vuelve al escritorio temporal:** retira la ISO y reinicia desde el disco virtual.
- **Mint no tiene conexión:** revisa en **Configuración → Red** que el adaptador esté habilitado, en modo **NAT** y con el cable virtual conectado.
   ![sin-conexion-mv](sin-conexion-mv.png)


















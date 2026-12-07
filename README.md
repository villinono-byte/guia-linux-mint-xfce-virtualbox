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

   ![Creación de la máquina virtual en VirtualBox](instalacon-mv.png)
    
4. Asigna **4096 MB de RAM y 2 CPU**. Crea un disco virtual **VDI dinámico de 30 GB**, sin conectar ningún disco físico. Revisa la configuración antes de iniciar la VM.
 
   ![Configuración de RAM, CPU y disco virtual en VirtualBox](configuracion-mv.png)

5. Pulsa siguiente. Saldrá una ventana con el resumen de la configuración. Asegurate que es correcto y pulsa terminar:
 
  ![Configuración de RAM, CPU y disco virtual en VirtualBox](resumen-config-mv.png)   

6. Inicia la máquina y elige **Iniciar**. Se abrirá un escritorio temporal desde la ISO. Haz doble clic en la segunda opción: **Start Linux Mint (in compatibility mode)**, y espera que se cargue Mint.

    ![Configuración de RAM, CPU y disco virtual en VirtualBox](resumen-config-mv.png) 
  


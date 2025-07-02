# Índice
- [Presentación](#presentación)
- [Requisitos](#requisitos)
  * [Hardware](#hardware)
  * [Software](#software)
  * [Dependencias](#dependencias)
- [Instalación y Configuración](#instalación-y-configuración)
  * [Ensamblaje](#ensamblaje)
  * [Configuración del demonio](#configuración-del-demonio)
    + [Habilitar el servicio](#habilitar-el-servicio)
    + [Deshabilitar el servicio (de ser necesario)](#deshabilitar-el-servicio-de-ser-necesario)
  * [Implementación del módulo del kernel](#implementación-del-módulo-del-kernel)
    + [Funcionalidades implementadas](#funcionalidades-implementadas)
    + [Flujo general de funcionamiento](#flujo-general-de-funcionamiento)
- [¿Cómo trabaja el proyecto?](#cómo-trabaja-el-proyecto)
  * [monitoreo_led.sh](#monitoreo_ledsh)
  * [monitoreo_led.service](#monitoreo_ledservice)
  * [led_module.c](#led_modulec)
  * [Makefile](#makefile)

# Presentación
Este proyecto tiene como objetivo comprender el proceso de implementación de un módulo dentro del kernel de Linux que interactúe con hardware externo (LED) y responda a eventos del espacio de usuario. Siguiendo este objetivo, se optó por monitorear la apertura y cierre de un archivo. Como cada editor de texto tiene una forma distinta de trabajar con archivos, se optó por diseñar el proyecto para trabajar con uno solo, se decidió usar _mousepad_.

# Requisitos
## Hardware
- Raspberry pi 4 
- Tarjeta de memoria micro SD de +16gb
- LED
- Resistencia de 100Ω o 200Ω 
- Cable jumper macho-hembra

## Software
- Ubuntu
- mousepad

## Dependencias
- pgrep
- inotify-tools

# Instalación y Configuración
## Que archivos descargar?
Para hacer funcionar este proyecto correctamente, es necesario descargar solamente los siguientes archivos

```monitoreo_led.sh ```

```monitoreo_led.service``` 

```led_module.c```

```Makefile```
 
>Nota: Todos los detalles para el correcto uso de estos archivos se encuentra en el README del proyecto y el resto de archivos son opcionales, están presentes por fines didacticos.

## Ensamblaje
Para ejecutar este proyecto correctamente, además de encender la Raspberry Pi y conectar sus periféricos básicos (monitor, teclado, mouse y red), fue necesario montar un pequeño circuito electrónico sobre una protoboard utilizando los pines GPIO de la Raspberry Pi. El propósito de este circuito es permitir el encendido y apagado de un LED en respuesta a comandos enviados desde el espacio de usuario, a través del módulo del kernel desarrollado.
La conexión del circuito se realizó de la siguiente manera:
- El pin físico 13 de la Raspberry Pi (correspondiente a GPIO27) se conectó a una resistencia limitadora de corriente.
- Esta resistencia se conectó en serie con el ánodo del LED (la pata más larga). La resistencia limitadora es necesaria para evitar dañar el LED o el pin GPIO debido a un exceso de corriente. Un valor comúnmente usado es entre 220Ω y 330Ω.
- El cátodo del LED (la pata más corta) se conectó al pin físico 6 de la Raspberry Pi, que actúa como tierra (GND).
- Todos los componentes se conectaron mediante cables tipo jumper y se montaron sobre una protoboard para facilitar el ensamblaje y la organización del circuito.
Este montaje permite que el módulo del kernel controle el estado lógico del pin GPIO27 para encender o apagar el LED de forma segura.
>Nota: La siguiente imagen presenta una simulación de emsamble para este proyecto.
<img width="671" alt="ensamble" src="https://github.com/user-attachments/assets/f24d7bc0-c084-4aea-8891-f1078c81080f" />


## Configuración del demonio
Primero, dentro del archivo _monitoreo_led.sh_, en la linea 5, después de _FILE_ debe estar la ruta al escritorio
```bash  
FILE=/home/tu-usuario/Escritorio/monitoreo_led.txt #ejemplo
```
El archivo _monitoreo_led.sh_ debe tener permisos de ejecución
```bash   
chmod +x monitoreo_led.sh
```
Mover o copiar el archivo _monitoreo_led/sh_ a _/usr/local/bin_  
```bash
sudo cp monitoreo_led.sh /usr/local/bin/monitoreo_led.sh #para copiar    
sudo mv monitoreo_led.sh /usr/local/bin/monitoreo_led.sh #para mover  
```
Luego se debe mover o copiar el archivo _monitoreo_led.ervice_ a _etc/systemctl/system_ 
```bash
 sudo cp monitoreo_led.service etc/systemctl/system/monitoreo_led.service #para copiar
 sudo mv monitoreo_led.service etc/systemctl/system/monitoreo_led.service #para mover
```
### Habilitar el servicio 
- Ejecutar en la terminal


| Comando                                                        | Descripción                                                                 |
|----------------------------------------------------------------|-----------------------------------------------------------------------------|
| `sudo systemctl daemon-reload`                                 | Recarga la configuración de los servicios  |
| `sudo systemctl enable monitor_led.service`                    | Habilita el servicio para que se inicie automáticamente al arrancar el sistema |
| `sudo systemctl start monitor_led.service`                     | Inicia la ejecución del servicio                             |
| `journalctl -u monitor_led.service -f`                         | Este no es necesario. Muestra en tiempo real la salida (logs) del servicio                       |
### Deshabilitar el servicio (de ser necesario)
- Ejecutar en la terminal

| Comando                                                        | Descripción                                                                 |
|----------------------------------------------------------------|-----------------------------------------------------------------------------|
| `sudo systemctl stop monitor_led.service`                      | Detiene la ejecución del servicio                                          |
| `sudo systemctl disable monitor_led.service`                   | Deshabilita el inicio automático del servicio                              |

## Implementación del módulo del kernel
Una parte esencial del proyecto fue el diseño y desarrollo de un módulo cargable del kernel de Linux (LKM), el cual se encarga de controlar directamente el encendido y apagado del LED conectado al pin GPIO27 (correspondiente al GPIO539 a nivel del sistema). El objetivo principal del módulo es permitir que el espacio de usuario controle el estado del LED a través de la escritura en un dispositivo de caracteres virtual expuesto en /dev/led_control. Esta funcionalidad satisface el objetivo de establecer una comunicación entre user space y kernel space mediante un archivo virtual.
### Funcionalidades implementadas 
- Registro de un dispositivo de caracteres con nombre /dev/led_control.
- Asignación segura del recurso GPIO (539) y configuración como salida.
- Manejo de la escritura desde userspace para interpretar comandos de encendido o apagado ("on" o "off").
- Control de encendido y apagado del LED mediante llamadas al subsistema GPIO.
- Liberación de recursos y apagado del LED al descargar el módulo.
- Registro de mensajes informativos en el log del kernel para facilitar el seguimiento del comportamiento del módulo.
### Flujo general de funcionamiento
1. Durante la inicialización del módulo (```led_init```), se solicita el GPIO 539 y se configura como salida. Si el GPIO no está disponible o ya está en uso, el módulo no se carga.
2. Se registra un dispositivo de caracteres y se crea la clase correspondiente para que el dispositivo aparezca en _/dev/led_control_.
3. La función de escritura (```dev_write```) recibe cadenas de texto desde user space. Si el texto recibido es "on", se enciende el LED. Si es "off", se apaga.
4. Al descargar el módulo (```led_exit```), se apaga el LED, se libera el GPIO y se destruyen las estructuras registradas (dispositivo, clase, número mayor).

# ¿Cómo trabaja el proyecto?
## monitoreo_led.sh
- Verifica si el archivo que se quiere monitorear existe, de lo contrario, crea un archivo llamado monitoreo_led.txt
- Realiza la comunicacióncon el módulo creado, mediante escritura en /dev/led_control, conectando así el userspace y el kernelspace.
- Verifica si las pgrep y inotify-tools están instalados
- Ejecuta una función en segundo plano que emplea pgrep para verificar constantemente si el editor tiene el archivo abierto, y solicita al modulo que encienda o apague el led dependiendo de si está abierto o cerrado.
- Al mismo tiempo utiliza inotifywait para revisar eventos de apertura o guardado que involucren al archivo
## monitoreo_led.service
- Se encarga de configurar un demonio que ejecuta el archivo monitoreo_led.sh de forma contínua, con permisos de superusuario
## led_module.c 
- Contiene el código fuente del módulo del kernel.
- Define un dispositivo de caracteres que permite controlar el encendido y apagado de un LED conectado al GPIO de la Raspberry Pi.
- Establece una interfaz de comunicación entre el espacio de usuario y el kernel mediante operaciones de escritura sobre un archivo en /dev.
- Controla directamente el estado lógico del pin GPIO a través de las funciones de la API del kernel.
## Makefile 
-  Archivo encargado de compilar el módulo usando el sistema Kbuild.
- Define las reglas necesarias para generar el archivo .ko a partir del código fuente.
- Permite compilar el módulo contra los encabezados del kernel activo en la Raspberry Pi.
- Es fundamental para integrar el módulo correctamente con el sistema operativo y asegurar su compatibilidad.
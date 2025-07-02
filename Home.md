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
- [¿Cómo trabaja el proyecto?](#cómo-trabaja-el-proyecto)
  * [monitoreo_led.sh](#monitoreo_ledsh)
  * [monitoreo_led.service](#monitoreo_ledservice)

# Presentación
Este proyecto tiene como objetivo comprender el proceso de implementación de un modulo dentro del kernel de Linux que interactue con hardware externo (LED) y responda a eventos del espacio de usuario. Siguiendo este objetivo, se optó por monitorear la apertura y cierre de un archivo. Como cada editor de texto tiene una forma distinta de trabajar con archivos, se optó por diseñar el proyecto para trabajar con uno solo, se decidió usar mousepad.

# Requisitos
## Hardware
- Raspberry pi 4 

## Software
- Ubuntu
- mousepad

## Dependencias
- pgrep
- inotify-tools

# Instalación y Configuración
## Que archivos descargar?
Para hacer funcionar este proyecto correctamente, es necesario descargar solamente los siguientes archivos
- monitoreo_led.sh → Código encargado de monitorear el .txt.
- monitoreo_led.service → Archivo necesario para instaurar el demonio.
- led_module.c → Contiene el código fuente del módulo del kernel.
- Makefile → Archivo necesario para compilar el módulo usando el sistema Kbuild.

El resto de archivos son opcionales, y estan principalmente para fines didacticos.< 

## Ensamblaje
aqui va como se arma el proyecto en el protoboard

## Configuración del demonio
- primero, dentro del archivo _monitoreo_led.sh_, en la linea 5, después de _FILE_ debe estar la ruta al escritorio
```bash  
FILE=/home/tu-usuario/Escritorio/monitoreo_led.txt #ejemplo
```
- El archivo _monitoreo_led.sh_ debe tener permisos de ejecución
```bash   
chmod +x monitoreo_led.sh
```
- mover o copiar el archivo monitoreo_led/sh a /usr/local/bin  
sudo cp monitoreo_led.sh /usr/local/bin/monitoreo_led.sh para copiar    
sudo mv monitoreo_led.sh /usr/local/bin/monitoreo_led.sh para mover  

- luego se debe mover o copiar el archivo monitoreo_led.ervice a etc/systemctl/system, 
 sudo cp monitoreo_led.service etc/systemctl/system/monitoreo_led.service para copiar
 sudo mv monitoreo_led.service etc/systemctl/system/monitoreo_led.service para mover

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

# ¿Cómo trabaja el proyecto?
## monitoreo_led.sh
- Verifica si el archivo que se quiere monitorear existe, de lo contrario, crea un archivo llamado monitoreo_led.txt
- Verifica si las pgrep y inotify-tools están instalados
- Ejecuta una función en segundo plano que emplea pgrep para verificar constantemente si el editor tiene el archivo abierto, y solicita al modulo que encienda o apague el led dependiendo de si está abierto o cerrado.
- Al mismo tiempo utiliza inotifywait para revisar eventos de apertura o guardado que involucren al archivo
## monitoreo_led.service
- Se encarga de configurar un demonio que ejecuta el archivo monitoreo_led.sh de forma contínua, con permisos de superusuario
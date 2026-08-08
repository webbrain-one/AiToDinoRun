

# AiToDinoRun

Este proyecto hace referencia a [playing atari with deep reinforcement learning](https://www.cs.toronto.edu/~vmnih/docs/dqn.pdf) y utiliza el código de https://blog.paperspace.com/dino-run/ para jugar al juego de Dino Run sin conexión de Google Chrome.

![](model/image_data/training_dinorun.gif)

Aquí, mi objetivo es practicar la creación de mi entorno de sistema virtual por mi cuenta, y tratar de entender cómo usar DRL (Deep Reinforcement Learning) para que el juego Dino de Chrome pueda comenzar a entrenarse y obtener una puntuación más alta que la de un jugador humano.

# Instalación

Primero necesitas clonar este repositorio y puedes configurarlo mediante la combinación A+B+C, A+C, B+C o solo C, y descargar [chromedriver](http://chromedriver.chromium.org/downloads), descomprimirlo y copiarlo en la carpeta model.

```shell=
git clone https://github.com/Anch9999/AiToDinoRun.git
```

### A. Virtualbox + Vagrant
Si no deseas que el proceso de entrenamiento del juego Dino ocupe todos los recursos de tu sistema, te recomiendo usar VirtualBox y Vagrant para controlar tu máquina. Es muy fácil de ajustar. Además, puedes cambiar los núcleos de CPU y el tamaño de memoria mediante el archivo Vagrantfile.
P.D. contraseña: vagrant

**(Para Linux)**
Si no has usado VirtualBox y Vagrant antes, copia el siguiente comando para instalarlos.

```shell=
sudo apt-get install -y virtualbox vagrant
```

Si estás listo, solo necesitas ir a la carpeta de Vagrant y escribir el siguiente comando, luego comenzará a construir automáticamente tu máquina virtual.
```shell=
vagrant up
```

**(Para Windows 10)**
1. Primero necesitas descargar [Oracle_VM_VirtualBox_Extension_Pack, VirtualBox-5.2.12-122591-Win](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html) y [Vagrant para Windows](https://www.vagrantup.com/downloads.html) e importar el paquete de extensión a tu herramienta VirtualBox en: Archivo -> Preferencias

![](model/image_data/windowplugin.PNG)

2. Aquí uso gitbash ejecutándolo como administrador. (haz clic derecho en el ícono de gitbash y deberías ver esta opción en el menú emergente)

3. Ve a la carpeta Vagrant de este repositorio y escribe el siguiente comando
```shell=
vagrant up
```
P.D. Ten en cuenta que para todas las aplicaciones que ejecutes en Windows 10, debes abrirlas usando la opción **"ejecutar como administrador"** para evitar que ocurran errores inesperados.

### B. VM de GCP
Por cierto, también puedes usar Google Cloud Platform para configurar tu máquina virtual; en la práctica, elegí 16 vCPU y 104 GB de memoria para mi VM. Luego, necesitas instalar las herramientas de interfaz gráfica y conectarte mediante VNC Viewer.

![](model/image_data/gcp.PNG)

* Crea una nueva regla de firewall en GCP y usa una conexión SSH

![](model/image_data/firewall.PNG)

```shell=
* sudo apt-get update
* sudo apt-get upgrade
* sudo apt-get install -y ubuntu-desktop gnome-panel gnome-core gnome-settings-daemon metacity nautilus gnome-terminal vnc4server
* vncserver
* type your password
* vim .vnc/xstartup
* copy below lines and paste to file the last line
gnome-panel &
gnome-settings-daemon &
metacity &
nautilus &
* vncserver -kill :1
* vncserver (remember your ip and port, we need use this to your local VNC viewer)
* type your ip and port in VNC viewer, and you should see your ubuntu desktop
```

### C. Usa pipenv para crear tu entorno virtual
Ahora usa pipenv para configurar el entorno virtual; si no has usado pipenv antes, ejecuta el siguiente comando
```shell=
sudo pip install pipenv
```
P.D. Si usas mi script de Vagrantfile y ejecutas vagrant up, pip debería estar instalado ya; de lo contrario, instala pip primero.

A continuación, comienza la configuración:

Descarga [chromedriver](http://chromedriver.chromium.org/downloads), descomprime y copia en la carpeta model

```shell=
pipenv --python 3.6
pipenv shell
cd your_local_AiToDinoRun_path/model
pip install -r requirements.txt (or you can use "pipenv install", but it feels slower than use pip)
jupyter notebook
```

Finalmente, puedes abrir Reinforcement Learning Dino Run.ipynb para comenzar a ejecutar tu juego Dino de DRP.

Espero que lo disfrutes :_)

P.D. Invoca init_cache() la primera vez.

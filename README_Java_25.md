## 🔥 Otros JDK/SDK confiables para Java.


| Distribución                     | Descripción breve                                                                              | Ideal para                                  |
| -------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **Adoptium Temurin**             | Uno de los más usados. Builds OpenJDK certificados, libres y con LTS.                          | Uso general, desarrollo y producción.       |
| **Azul Zulu**                    | Muy popular, con versiones antiguas y soporte extendido. Tienen edición gratuita y enterprise. | Empresas que necesitan soporte amplio.      |
| **BellSoft Liberica JDK**        | Compatible con Java SE. Ofrece versión Full con JavaFX incluido.                               | Apps que usan **JavaFX**.                   |
| **Microsoft Build of OpenJDK**   | Build oficial de Microsoft, usado para Azure, VSCode.                                          | Proyectos cloud con Azure/Microsoft.        |
| **GraalVM** (Oracle/Open Source) | JDK avanzado para alto performance, permite *native images* (ejecutables sin JVM).             | Microservicios rápidos, compilación nativa. |
| **SapMachine (SAP)**             | Build OpenJDK mantenido por SAP.                                                               | Entornos empresariales con SAP.             |
| **Red Hat OpenJDK**              | Distribución con soporte empresarial para Linux.                                               | Servidores y ambientes enterprise.          |

## 🟢 Método 1: Instalar manualmente desde .tar.gz

### Instalacion de java 25LTS en ubuntu 2024
<img width="652" height="265" alt="image" src="https://github.com/user-attachments/assets/4bdfd042-bf8f-4913-887b-a4861c747764" />


### 1.Mueve el archivo a /usr/lib/jvm (carpeta donde suelen ir los JDK)
```bash 
sudo mkdir -p /usr/lib/jvm
sudo mv OpenJDK25U-jdk_x64_linux_hotspot_25.0.1_8.tar.gz /usr/lib/jvm
cd /usr/lib/jvm
```

### 2.Extrae
```bash
sudo tar -xvf OpenJDK25U-jdk_x64_linux_hotspot_25.0.1_8.tar.gz
```

Esto creará una carpeta algo similar a:
```bash
jdk-25.0.1+8
```

### 3.Configura el sistema para reconocer el JDK
```bash
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk-25.0.1+8/bin/java 1
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk-25.0.1+8/bin/javac 1
```

### 4.Seleccionar la versión (si tienes varias)
```bash
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

### 5.Comprobar instalación:
```bash
java -version
javac -version
```
salida
```bash
openjdk version "25.0.1" 2025-10-21 LTS
OpenJDK Runtime Environment Temurin-25.0.1+8 (build 25.0.1+8-LTS)
OpenJDK 64-Bit Server VM Temurin-25.0.1+8 (build 25.0.1+8-LTS, mixed mode, sharing)
javac 25.0.1
```
-------
Borrar .tar
```bash
sudo rm /usr/lib/jvm/OpenJDK25U-jdk_x64_linux_hotspot_25.0.1_8.tar.gz
```

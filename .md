# OCR en Ubuntu: Captura de pantalla y texto al portapapeles

## Paso 0: Instalar dependencias

Abre la terminal y ejecuta:

``` bash
sudo apt update
sudo apt install tesseract-ocr tesseract-ocr-spa xclip gnome-screenshot
```

### ¿Qué hace cada paquete?

-   **tesseract-ocr** → motor OCR
-   **tesseract-ocr-spa** → idioma español
-   **xclip** → copiar texto al portapapeles
-   **gnome-screenshot** → capturador de pantalla de Ubuntu

------------------------------------------------------------------------

## Paso 1: Crear el script OCR

Abre la terminal:

``` bash
nano ~/ocr_ubuntu.sh
```

Pega este contenido:

``` bash
#!/bin/bash
# Script para captura de área de Ubuntu + OCR en español + copiar al portapapeles

# Archivo temporal
TMP_IMG=$(mktemp /tmp/captura_XXXXXX.png)

# Lanza el capturador de Ubuntu (área)
gnome-screenshot -a -f "$TMP_IMG"

# Espera 0.5s para asegurar que se guarde la imagen
sleep 0.5

# OCR en español y copiar al portapapeles
tesseract "$TMP_IMG" stdout -l spa | xclip -selection clipboard

# Mensaje
echo "Texto copiado al portapapeles ✔"

# Borra imagen temporal
rm "$TMP_IMG"
```

Guarda y cierra: **Ctrl + O → Enter → Ctrl + X**

------------------------------------------------------------------------

## Paso 2: Dar permisos de ejecución

``` bash
chmod +x ~/ocr_ubuntu.sh
```

------------------------------------------------------------------------

## Paso 3: Probar el script

``` bash
~/ocr_ubuntu.sh
```

Aparecerá el capturador de área.

1.  Selecciona un área en pantalla
2.  Se ejecuta OCR automáticamente
3.  El texto queda en el portapapeles
4.  Pégalo con **Ctrl + V**

------------------------------------------------------------------------

### ✔ Script funcional y rápido para OCR en Ubuntu

# Detección de Objetos con YOLOv3

Este proyecto utiliza el modelo YOLOv3 para detectar objetos en tiempo real desde una cámara o video.

## Requisitos

- Python 3.x
- Librerías necesarias: `opencv-python`, `numpy`

## Instalación

1. Clona este repositorio:
    ```
    git clone https://github.com/tu_usuario/deteccion_objetos.git
    ```

2. Navega a la carpeta del proyecto:
    ```
    cd deteccion_objetos
    ```

3. Instala las dependencias:
    ```
    pip install -r requirements.txt
    ```

4. Descarga los archivos de pesos y configuración de YOLO desde los enlaces:
    - [yolov3.weights](https://pjreddie.com/media/files/yolov3.weights)
    - [yolov3.cfg](https://github.com/pjreddie/darknet/blob/master/cfg/yolov3.cfg)
    - [coco.names](https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names)

   Colócalos en la misma carpeta donde está el archivo `deteccion_objetos.py`.

5. Ejecuta el programa:
    ```
    python deteccion_objetos.py
    ```

## Uso

Este programa abrirá la cámara de tu dispositivo y comenzará a detectar objetos en tiempo real.

Para detener el programa, presiona la tecla `q`.

# CIFAR-10 CNN — Notebook

Notebook de Jupyter que entrena dos modelos CNN sobre el dataset CIFAR-10.

## Estructura del proyecto

```
cifar10_notebook/
├── cifar10_cnn.ipynb     ← notebook principal
├── outputs/              ← gráficas (se crean al ejecutar)
├── models/               ← modelos guardados (se crean al ejecutar)
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

---

## Opción A — Docker (recomendado)

### Requisitos
- Docker Desktop instalado y corriendo

### Pasos

```bash
# 1. Construir la imagen (solo la primera vez)
docker compose build

# 2. Levantar Jupyter
docker compose up
```

Luego abre tu navegador en: **http://localhost:8888**

Haz clic en `cifar10_cnn.ipynb` y ejecuta las celdas con `Shift + Enter`.

Para detener el servidor:
```bash
docker compose down
```

---

## Opción B — WSL (Ubuntu en Windows)

Si tenés Ubuntu corriendo en Windows con WSL, seguí estos pasos desde la **terminal de Ubuntu**.

### 1. Verificar que estás en WSL

```bash
uname -a
# Debería decir algo como: Linux ... Microsoft ...
```

### 2. Instalar Python y pip (si no los tenés)

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv -y
```

### 3. Crear entorno virtual

```bash
# Dentro de la carpeta del proyecto
python3 -m venv .venv
source .venv/bin/activate
```

Vas a ver `(.venv)` al inicio de la línea — eso confirma que el entorno está activo.

### 4. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 5. Levantar Jupyter

```bash
jupyter notebook --no-browser --port=8888
```

Jupyter te va a mostrar una URL en la terminal, algo así:
```
http://127.0.0.1:8888/?token=abc123...
```

Copia esa URL y pégala en el navegador de Windows (**Chrome, Edge, etc.**).

### 6. Abrir el notebook

Hacé clic en `cifar10_cnn.ipynb` y ejecutá las celdas con `Shift + Enter`.

---

## Archivos generados

Después de ejecutar todas las celdas vas a encontrar:

| Archivo | Descripción |
|---------|-------------|
| `outputs/sample_images.png` | Ejemplos del dataset |
| `outputs/training_comparison.png` | Curvas de entrenamiento v1 vs v2 |
| `outputs/confusion_matrix.png` | Matriz de confusión del modelo v2 |
| `outputs/sample_predictions.png` | Imágenes de prueba con predicciones |
| `models/model_v1.keras` | Modelo base guardado |
| `models/model_v2.keras` | Modelo con dropout guardado |

---

## Las 10 clases

Airplane · Car · Bird · Cat · Deer · Dog · Frog · Horse · Ship · Truck

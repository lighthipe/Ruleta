# 🎡 Ruleta de Premios

Una aplicación interactiva de ruleta con probabilidades personalizables. El diseño visual muestra todos los colores como si tuvieran igual probabilidad, mientras que las probabilidades reales se configuran en el código Python.

## Características

✨ **Diseño Visual Uniforme**: Todos los segmentos se ven del mismo tamaño
📊 **Probabilidades Personalizables**: Configura las probabilidades en el código Python
🎨 **Colores Automáticos**: Cada opción tiene un color único
📱 **Responsive**: Funciona en desktop y móvil
⚡ **Animación Suave**: Giro con animación realista

## Instalación

### 1. Clonar el repositorio
```bash
git clone https://github.com/lighthipe/ruleta.git
cd ruleta
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Ejecutar la aplicación
```bash
python app.py
```

La aplicación estará disponible en: `http://localhost:5000`

## Configurar Probabilidades

Abre el archivo `app.py` y busca la sección `ROULETTE_OPTIONS`. Aquí puedes modificar:

```python
ROULETTE_OPTIONS = [
    {
        "name": "Premio 1",
        "color": "hsl(0deg, 70%, 60%)",
        "probability": 20  # 20% de probabilidad
    },
    {
        "name": "Premio 2",
        "color": "hsl(45deg, 70%, 60%)",
        "probability": 15  # 15% de probabilidad
    },
    # ... más opciones
]
```

**Importante**: Las probabilidades deben sumar **100%**

### Ejemplos de Configuración

#### Ruleta Equitativa (8 opciones iguales)
```python
ROULETTE_OPTIONS = [
    {"name": "Premio 1", "probability": 12.5},
    {"name": "Premio 2", "probability": 12.5},
    {"name": "Premio 3", "probability": 12.5},
    {"name": "Premio 4", "probability": 12.5},
    {"name": "Premio 5", "probability": 12.5},
    {"name": "Premio 6", "probability": 12.5},
    {"name": "Premio 7", "probability": 12.5},
    {"name": "Premio 8", "probability": 12.5},
]
```

#### Ruleta Desigual
```python
ROULETTE_OPTIONS = [
    {"name": "Jackpot", "probability": 1},      # Muy raro (1%)
    {"name": "Gran Premio", "probability": 9},  # Raro (9%)
    {"name": "Premio Normal", "probability": 45},  # Común (45%)
    {"name": "Pequeño Premio", "probability": 45},  # Común (45%)
    # ... más opciones
]
```

## Estructura de Archivos

```
ruleta/
├── index.html          # Interfaz HTML
├── style.css          # Estilos CSS
├── script.js          # Lógica del frontend
├── app.py             # Backend en Python (Flask)
├── requirements.txt   # Dependencias
└── README.md          # Este archivo
```

## Cómo Funciona

1. **Frontend (HTML/CSS/JS)**: Muestra una ruleta visual con 8 segmentos de igual tamaño
2. **Backend (Python/Flask)**: Maneja la lógica de probabilidades y selecciona el ganador
3. **Probabilidades**: Se configuran en `app.py` pero no afectan el diseño visual

### Flujo de Giro

1. Usuario hace clic en "GIRAR RULETA"
2. JavaScript envía solicitud POST al servidor
3. Python calcula el ganador basado en probabilidades
4. La ruleta gira hacia el resultado
5. Se muestra el premio ganado

## API Endpoints

### GET `/api/get-roulette-data`
Obtiene la configuración actual de la ruleta

**Respuesta:**
```json
{
  "options": [
    {
      "name": "Premio 1",
      "color": "hsl(0deg, 70%, 60%)",
      "probability": 20
    },
    ...
  ]
}
```

### POST `/api/spin-roulette`
Realiza un giro y devuelve el ganador

**Respuesta:**
```json
{
  "selectedIndex": 3,
  "selectedName": "Premio 4",
  "probability": 25
}
```

## Personalización

### Cambiar Nombres de Premios
En `app.py`, modifica el campo `"name"`:
```python
{"name": "Tu Premio", "probability": 25}
```

### Agregar Más Segmentos
Añade más elementos a `ROULETTE_OPTIONS`:
```python
ROULETTE_OPTIONS = [
    # ... 8 opciones existentes ...
    {
        "name": "Premio 9",
        "color": "hsl(360deg, 70%, 60%)",
        "probability": 12.5
    }
]
```

**Nota**: Si cambias la cantidad de segmentos, necesitarás ajustar el CSS en `style.css` para que se muestren correctamente.

### Cambiar Colores
Modifica los valores HSL en `app.py`:
```python
"color": "hsl(120deg, 70%, 60%)"  # Verde
```

## Troubleshooting

### Error: "Module 'flask' not found"
```bash
pip install -r requirements.txt
```

### Las probabilidades no suman 100%
El servidor mostrará una advertencia. Revisa que todos los porcentajes sumen exactamente 100%.

### La ruleta no se ve correctamente
Asegúrate de que los archivos CSS y JavaScript se están cargando correctamente (abre la consola del navegador con F12).

## Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

## Contribuciones

¡Las contribuciones son bienvenidas! Si tienes sugerencias o mejoras, abre un issue o un pull request.

---

¿Preguntas? Crea un issue en el repositorio 🎡

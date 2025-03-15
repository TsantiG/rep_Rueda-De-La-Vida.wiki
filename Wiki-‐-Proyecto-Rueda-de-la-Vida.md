# 📖 Wiki - Proyecto RuedaVida  

Bienvenido a la documentación oficial del proyecto **RuedaVida**. Aquí encontrarás información detallada sobre el uso, instalación, estructura del código y guías para desarrolladores.

---

## 📌 **Descripción del Proyecto**  
**RuedaVida** es una aplicación web desarrollada en **Python y Flask** para el análisis de datos de empleados mediante encuestas, permitiendo visualizar información a través de gráficos e informes.

🔹 **Lenguaje principal**: Python  
🔹 **Framework**: Flask  
🔹 **Base de datos**: MySQL  
🔹 **Interfaz**: HTML + Bootstrap + css + js

---

## 📂 **Índice**  
1. [[Requisitos e Instalación](https://chatgpt.com/c/67d3821a-bb5c-8002-9b98-be0849515e6d#-requisitos-e-instalacion)]
2. [[Estructura del Proyecto](https://chatgpt.com/c/67d3821a-bb5c-8002-9b98-be0849515e6d#-estructura-del-proyecto)]
3. [[Uso del Proyecto](https://chatgpt.com/c/67d3821a-bb5c-8002-9b98-be0849515e6d#-uso-del-proyecto)]
4. [[Explicación del Código](https://chatgpt.com/c/67d3821a-bb5c-8002-9b98-be0849515e6d#-explicacion-del-codigo)]
5. [[Licencia](https://chatgpt.com/c/67d3821a-bb5c-8002-9b98-be0849515e6d#-licencia)]
6. [[Contribuciones](https://chatgpt.com/c/67d3821a-bb5c-8002-9b98-be0849515e6d#-contribuciones)]

---

## ⚙️ **Requisitos e Instalación**  

### 📌 **Requisitos previos**  
Antes de instalar, asegúrate de tener instalado lo siguiente en tu sistema:  
✅ **Python** (versión 3.8+)  
✅ **pip** (administrador de paquetes de Python)  
✅ **Git** (para clonar el repositorio)  
✅ **XAMPP o MySQL Server** (para la base de datos)  

### 🛠 **Instalación**  
1️⃣ **Clonar el repositorio:**  
```sh
 git clone https://github.com/TsantiG/rep_Rueda-De-La-Vida.git
```

2️⃣ **Crear entorno virtual y activarlo:**  
```sh
cd rep_Rueda-De-La-Vida
python -m venv venv
```

3️⃣ **Instalar dependencias:**  
```sh
pip install -r requirements.txt
```
(Nota: Agrega un archivo `requirements.txt` si no lo tienes, incluyendo todas las dependencias necesarias.)  

4️⃣ **Configurar la base de datos:**  
Ejecuta el código SQL del archivo `db.txt` en MySQL. Usa el puerto **3306** de XAMPP o tu servidor MySQL.  

5️⃣ **Iniciar la aplicación:**  
```sh
python app.py
```
---

## 📂 **Estructura del Proyecto**  

```plaintext
rep_Rueda-De-La-Vida/
│── rueda_vida_app/    # Código principal
│   ├── __pycache__/   # Archivos de caché de Python
│   ├── templates/     # Archivos HTML
│   ├── static/        # CSS, JS e imágenes
│   ├── app.py        # Archivo principal de Flask
│   ├── config.py     # Configuración y conexión a BD
│   └── db.txt        # Código SQL para la base de datos
│── documentacion/    # Documentos y reportes
│── venv/             # Entorno virtual
└── README.md         # Archivo README principal
```

🔹 **`app.py`**: Controlador principal de Flask.  
🔹 **`config.py`**: Configuración del servidor y conexión a MySQL.  
🔹 **`templates/`**: Contiene las vistas en HTML.  
🔹 **`static/`**: Archivos estáticos como CSS, imágenes y JavaScript.  

---

## 🚀 **Uso del Proyecto**  

🔹 **Acceso al sistema**: Ingresar con un usuario registrado en la base de datos.  
🔹 **Análisis de datos**: Visualizar informes y gráficos generados.  
🔹 **Exportación de reportes**: Guardar informes en formato **PDF** o **Excel**.  

**Endpoints principales**:  
📌 `/login` - Iniciar sesión.  
📌 `/dashboard` - Panel principal con gráficos.  
📌 `/reportes` - Generación de informes.  

---

## 🖥 **Explicación del Código**  
*(Sección para agregar detalles del código, puedes ir llenándola con explicaciones más técnicas.)*  

### 🔹 **Controladores en `app.py`** ejemplo.  
```python

 # todo el back se encuenta en este archivo principal.
@app.route("/dashboard")
def dashboard():
    datos = obtener_datos()
    return render_template("dashboard.html", datos=datos)
```
🔹 **Explicación**: Obtiene los datos y los envía a la plantilla `dashboard.html`.  

### 🔹 **Modelo de conexión a la base de datos en `config.py`**  
```python
import os
from dotenv import load_dotenv

load_dotenv()

class Config:
    SECRET_KEY = os.environ.get('SECRET_KEY') or 'tu_clave_secreta_dificil_de_adivinar'
    
    # Configuración de la base de datos MySQL
    MYSQL_HOST = os.environ.get('MYSQL_HOST') or 'localhost'
    MYSQL_USER = os.environ.get('MYSQL_USER') or 'root'
    MYSQL_PASSWORD = os.environ.get('MYSQL_PASSWORD') or ''
    MYSQL_DB = os.environ.get('MYSQL_DB') or 'rueda_vida'
    MYSQL_CURSORCLASS = 'DictCursor'
    
    # Otras configuraciones
    UPLOAD_FOLDER = os.path.join('static', 'uploads')
    MAX_CONTENT_LENGTH = 16 * 1024 * 1024  # 16MB max

```
🔹 **Explicación**: requirements.txt.
> aqui se encuentran los versionamientos de todas las bibliotecas utilizadas.

---

## 📄 **Licencia**  
Este proyecto está bajo la **Licencia Apache 2.0**. Para más detalles, consulta el archivo `LICENSE` en la wiki.

---

## 🤝 **Contribuciones**  
Las contribuciones son bienvenidas. Sigue estos pasos para contribuir al proyecto:

1️⃣ Haz un **fork** del repositorio.  
2️⃣ Crea una nueva rama: `git checkout -b feature-nueva`.  
3️⃣ Realiza cambios y sube tus commits: `git commit -m "Agregado X"`.  
4️⃣ Envía un **Pull Request**.  

🚨 **Nota**: No edites directamente la rama `main`. Usa ramas separadas para cada nueva función o corrección.  

---

## 📸 **Previsualización del Proyecto**  
Aquí puedes ver algunas capturas del proyecto en funcionamiento:  

### 🔹 **Página Principal**  
![Home Page](https://github.com/jdsuarez23/imagenes_rueda_vida/blob/main/inicio.png)  

### 🔹 **Dashboard de datos**  
![Dashboard](https://github.com/jdsuarez23/imagenes_rueda_vida/blob/main/grafica%20rueda%20de%20vida.png)  

### 🔹 **Informe generado**  
![Informe](https://github.com/jdsuarez23/imagenes_rueda_vida/blob/main/informe_usuario_rueda_vida_2_page-0001.jpg)  

---

## 📌 **Notas Finales**  
- **Si encuentras un error o bug, por favor repórtalo en la sección de Issues del repositorio.**  
- **Para preguntas o sugerencias, contacta a los desarrolladores en GitHub.**  

🚀 **Desarrollado por:**  
👨‍💻 Juan David Suarez  
👨‍💻 Dayan Berrio Toro  
👨‍💻 Andres Monsalve Perez  
👨‍💻 Santiago Gallego Gutierrez
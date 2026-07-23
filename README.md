# Portfolio Profesional - Carla Bordon

Este es el repositorio del portfolio profesional de **Carla Bordon**, Enfermera Profesional. El sitio web ha sido diseñado siguiendo estándares modernos de diseño web, optimización SEO y diseño adaptativo (responsive).

## 🚀 Tecnologías Utilizadas

- **HTML5 & CSS3** (Estructura semántica y diseño moderno)
- **Bootstrap 5** (Layout general y componentes responsivos)
- **SASS** (Preprocesador para modularidad, variables y mixins de estilos)
- **Flexbox** (Alineación y distribución de elementos de la interfaz)
- **CSS Grid** (Grilla interactiva de habilidades clínicas y referencias)
- **CSS Animations** (Micro-animaciones fluidas al cargar y al interactuar con elementos)
- **SEO** (Optimización en motores de búsqueda: metaetiquetas descriptivas, Open Graph y jerarquía semántica)

## 📁 Estructura del Proyecto

El sitio web está compuesto por 3 páginas principales:
1. **`index.html`** (Inicio / Perfil): Presentación, habilidades principales e idiomas.
2. **`experiencia.html`** (Trayectoria): Timeline interactivo de experiencia laboral y formación académica.
3. **`contacto.html`** (Contacto): Información directa (teléfono, email, ubicación), formulario de contacto y referencias profesionales recomendadas.
4. **`scss/main.scss`**: Archivo SASS principal con todas las variables, grillas, flexbox y animaciones personalizadas.
5. **`css/style.css`**: Archivo CSS final compilado a partir de SASS.
6. **`assets/img/`**: Directorio de recursos visuales, que incluye la foto de perfil generada profesionalmente.

## 🛠️ Cómo Compilar y Ejecutar Localmente

### 1. Requisitos Previos
Para poder compilar los archivos SASS de forma dinámica, asegúrate de tener una terminal activa. No requieres Node.js instalado, ya que el proyecto incluye un compilador portable de Dart-Sass en la carpeta `bin/`.

### 2. Compilar SASS a CSS
Si realizas modificaciones en `scss/main.scss`, puedes volver a compilar el archivo CSS final ejecutando el siguiente comando en la terminal:

#### En Windows (Powershell o CMD):
```bash
bin/dart-sass/sass.bat scss/main.scss css/style.css
```

#### Modo Observador (Watch) para recompilar automáticamente al guardar cambios:
```bash
bin/dart-sass/sass.bat --watch scss/main.scss:css/style.css
```

### 3. Visualizar el Proyecto
Puedes abrir cualquiera de los archivos `.html` directamente en tu navegador preferido o servir el proyecto localmente mediante un servidor ligero (ej. Live Server en VS Code o ejecutando `python -m http.server` en la terminal).

## 📦 Publicación en GitHub Pages

Para publicar este portfolio en GitHub de forma gratuita mediante GitHub Pages:

1. **Inicializar Git localmente**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Portfolio de Carla Bordon"
   ```

2. **Crear un repositorio en GitHub** (público) llamado `portfolio` o similar.

3. **Subir los archivos a tu repositorio de GitHub**:
   ```bash
   git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
   git branch -M main
   git push -u origin main
   ```

4. **Activar GitHub Pages**:
   - En tu repositorio de GitHub, ve a **Settings** (Configuración) > **Pages**.
   - En la sección **Build and deployment**, selecciona la rama `main` y la carpeta `/ (root)`.
   - Haz clic en **Save** (Guardar).
   - ¡Tu sitio web estará publicado en `https://TU_USUARIO.github.io/TU_REPOSITORIO/` en unos minutos!

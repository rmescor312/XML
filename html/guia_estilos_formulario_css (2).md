# Guía: Añadir CSS a registro.html

## Objetivo
Estilizar registro2.html para que se vea con un diseño moderno y profesional.

---

## Resultado final 

Primera parte
![alt text](image.png)

Segunda parte
![alt text](image-1.png)
---

## PASO 1: Añadir la etiqueta `<style>` en el `<head>`

Después de la etiqueta `<title>`, añade un bloque `<style>` con todo el CSS. Este bloque debe contener los estilos globales y específicos del formulario.

**Ubicación en el archivo:**
```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registro de usuario</title>
    <!-- AQUÍ AÑADIR EL BLOQUE <style> -->
</head>
```

---

## PASO 2: Copiar el bloque `<style>` completo

Copia todo el siguiente código CSS y pégalo dentro de un bloque `<style>` en el `<head>`:

```css
<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }
    
    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        min-height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        padding: 20px;
    }
    
    .container {
        background: white;
        border-radius: 10px;
        box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        padding: 40px;
        max-width: 600px;
        width: 100%;
    }
    
    h1 {
        color: #333;
        margin-bottom: 10px;
        text-align: center;
    }
    
    .description {
        color: #666;
        text-align: center;
        margin-bottom: 30px;
        font-size: 14px;
    }
    
    fieldset {
        border: 2px solid #667eea;
        border-radius: 8px;
        padding: 20px;
        margin-bottom: 20px;
    }
    
    legend {
        color: #667eea;
        font-weight: bold;
        padding: 0 10px;
    }
    
    .form-group {
        margin-bottom: 20px;
    }
    
    label {
        display: block;
        margin-bottom: 8px;
        color: #333;
        font-weight: 500;
        font-size: 14px;
    }
    
    input[type="text"],
    input[type="email"],
    input[type="password"],
    input[type="date"],
    input[type="file"],
    select,
    textarea {
        width: 100%;
        padding: 12px;
        border: 1px solid #ddd;
        border-radius: 5px;
        font-family: inherit;
        font-size: 14px;
        transition: border-color 0.3s, box-shadow 0.3s;
    }
    
    input[type="text"]:focus,
    input[type="email"]:focus,
    input[type="password"]:focus,
    input[type="date"]:focus,
    input[type="file"]:focus,
    select:focus,
    textarea:focus {
        border-color: #667eea;
        box-shadow: 0 0 5px rgba(102, 126, 234, 0.3);
        outline: none;
    }
    
    textarea {
        resize: vertical;
        min-height: 100px;
    }
    
    .radio-group,
    .checkbox-group {
        display: flex;
        flex-direction: column;
        gap: 10px;
    }
    
    .radio-item,
    .checkbox-item {
        display: flex;
        align-items: center;
        gap: 8px;
    }
    
    input[type="radio"],
    input[type="checkbox"] {
        cursor: pointer;
        width: 18px;
        height: 18px;
    }
    
    .radio-item label,
    .checkbox-item label {
        margin-bottom: 0;
        font-weight: normal;
        cursor: pointer;
    }
    
    input[type="range"] {
        width: 100%;
        cursor: pointer;
    }
    
    .range-value {
        text-align: center;
        color: #667eea;
        font-weight: bold;
        margin-top: 8px;
    }
    
    .form-buttons {
        display: flex;
        gap: 15px;
        margin-top: 30px;
    }
    
    button {
        flex: 1;
        padding: 12px;
        border: none;
        border-radius: 5px;
        font-size: 16px;
        font-weight: bold;
        cursor: pointer;
        transition: transform 0.2s, box-shadow 0.2s;
    }
    
    button[type="submit"] {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
    }
    
    button[type="submit"]:hover {
        transform: translateY(-2px);
        box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
    }
    
    button[type="reset"] {
        background: #f0f0f0;
        color: #333;
        border: 2px solid #ddd;
    }
    
    button[type="reset"]:hover {
        background: #e8e8e8;
    }
    
    button:focus {
        outline: none;
    }
</style>
```

---

## PASO 3: Envolver el formulario en un contenedor `<div class="container">`

Actualmente el formulario está directamente en el `<body>`. Debe estar dentro de un `<div>` con clase `container`.

**Cambiar de:**
```html
<body>
    <h1>Registro de Usuario</h1>
    <form method="POST" action="procesar_registro.php">
        ...
    </form>
</body>
```

**A:**
```html
<body>
    <div class="container">
        <h1>Registro de Usuario</h1>
        <form method="POST" action="procesar_registro.php">
            ...
        </form>
    </div>
</body>
```

---

## PASO 4: Restructurar el HTML para que los estilos apliquen correctamente

El HTML actual tiene un formato simple con `<br>` y `<br><br>`. Debe reestructurarse en `<div class="form-group">` para que los estilos CSS apliquen correctamente.

### 4.1 Fieldset 1: Información Personal

**Cambiar de:**
```html
<label for="nombre">Nombre completo:</label><br>
<input type="text" id="nombre" name="nombre" required><br><br>
```

**A:**
```html
<div class="form-group">
    <label for="nombre">Nombre completo *</label>
    <input type="text" id="nombre" name="nombre" required placeholder="Juan Pérez">
</div>
```

**Aplicar esto a TODOS los campos de entrada:**
- `nombre`
- `email`
- `password`
- `fecha_nacimiento`

### 4.2 Radio buttons (Género)

**Cambiar de:**
```html
<p>Género:</p>
<input type="radio" id="genero_masculino" name="genero" value="masculino">
<label for="genero_masculino">Masculino</label><br>
<input type="radio" id="genero_femenino" name="genero" value="femenino" checked>
<label for="genero_femenino">Femenino</label><br>
<input type="radio" id="genero_otro" name="genero" value="otro">
<label for="genero_otro">Prefiero no decirlo</label><br><br>
```

**A:**
```html
<div class="form-group">
    <label>Género</label>
    <div class="radio-group">
        <div class="radio-item">
            <input type="radio" id="genero_masculino" name="genero" value="masculino">
            <label for="genero_masculino">Masculino</label>
        </div>
        <div class="radio-item">
            <input type="radio" id="genero_femenino" name="genero" value="femenino" checked>
            <label for="genero_femenino">Femenino</label>
        </div>
        <div class="radio-item">
            <input type="radio" id="genero_otro" name="genero" value="otro">
            <label for="genero_otro">Prefiero no decirlo</label>
        </div>
    </div>
</div>
```

### 4.3 Select (País)

**Cambiar de:**
```html
<label for="pais">País de residencia:</label><br>
<select id="pais" name="pais" required>
    ...
</select><br><br>
```

**A:**
```html
<div class="form-group">
    <label for="pais">País</label>
    <select id="pais" name="pais">
        <option value="">Selecciona un país</option>
        <option value="argentina">Argentina</option>
        <option value="brasil">Brasil</option>
        <option value="chile">Chile</option>
        <option value="españa">España</option>
        <option value="mexico">México</option>
    </select>
</div>
```

### 4.4 Fieldset 2: Información Técnica

**Cambiar los checkboxes de:**
```html
<label for="lenguajes">Lenguajes de programación que conoces:</label><br>
<input type="checkbox" id="lenguajes" name="lenguajes" value="python"> Python<br>
<input type="checkbox" id="lenguajes" name="lenguajes" value="java"> Java<br>
...
```

**A:**
```html
<div class="form-group">
    <label>Lenguajes de programación que conoces</label>
    <div class="checkbox-group">
        <div class="checkbox-item">
            <input type="checkbox" id="html" name="lenguajes" value="html">
            <label for="html">HTML</label>
        </div>
        <div class="checkbox-item">
            <input type="checkbox" id="css" name="lenguajes" value="css">
            <label for="css">CSS</label>
        </div>
        <div class="checkbox-item">
            <input type="checkbox" id="javascript" name="lenguajes" value="javascript">
            <label for="javascript">JavaScript</label>
        </div>
        <div class="checkbox-item">
            <input type="checkbox" id="python" name="lenguajes" value="python">
            <label for="python">Python</label>
        </div>
    </div>
</div>
```

### 4.5 File input (Foto)

**Cambiar de:**
```html
<label for="foto">Foto</label>
<input type="file" id="foto" name="foto" ><br><br>
```

**A:**
```html
<div class="form-group">
    <label for="foto">Sube tu foto de perfil</label>
    <input type="file" id="foto" name="foto" accept="image/*">
</div>
```

### 4.6 Range input (Experiencia)

**Cambiar de:**
```html
<input type="range" id="experiencia" name="experiencia" min="0" max="10" value="0">
<label for="experiencia">Años de experiencia en programación: <span id="exp_value">0</span></label><br><br>
```

**A:**
```html
<div class="form-group">
    <label for="experiencia">Nivel de experiencia: <span id="valorExperiencia">5</span>/10</label>
    <input type="range" id="experiencia" name="experiencia" min="1" max="10" value="5">
    <div class="range-value" id="rangeValue">5</div>
</div>
```

**Y añadir el script:**
```javascript
const rangeInput = document.getElementById('experiencia');
const rangeValue = document.getElementById('rangeValue');
const valorExperiencia = document.getElementById('valorExperiencia');

rangeInput.addEventListener('input', function() {
    rangeValue.textContent = this.value;
    valorExperiencia.textContent = this.value;
});
```

### 4.7 Fieldset 3: Comentarios

**Cambiar de:**
```html
<label for="comentarios">Comentarios:</label><br>
<textarea id="comentarios" name="comentarios" rows="4" cols="50"></textarea><br><br>
```

**A:**
```html
<div class="form-group">
    <label for="comentarios">Comentarios adicionales</label>
    <textarea id="comentarios" name="comentarios" placeholder="Cuéntanos más sobre ti..."></textarea>
</div>
```

### 4.8 Botones

**Cambiar de:**
```html
<button type="submit">Enviar Registro</button>
<button type="reset">Limpiar Formulario</button>
```

**A:**
```html
<div class="form-buttons">
    <button type="submit">Enviar Registro</button>
    <button type="reset">Limpiar Formulario</button>
</div>
```

---

## RESUMEN DE CAMBIOS

1. ✅ Añadir `<style>` en el `<head>`
2. ✅ Envolver contenido en `<div class="container">`
3. ✅ Envolver cada campo en `<div class="form-group">`
4. ✅ Envolver radio buttons en `<div class="radio-group">` y cada uno en `<div class="radio-item">`
5. ✅ Envolver checkboxes en `<div class="checkbox-group">` y cada uno en `<div class="checkbox-item">`
6. ✅ Envolver botones en `<div class="form-buttons">`
7. ✅ Actualizar atributos de inputs (placeholders, aria-labels, etc.)
8. ✅ Actualizar el script JavaScript del range

---

## RESULTADO FINAL

Una vez aplicados todos estos cambios, `registro2.html` tendrá:
- ✨ Fondo degradado púrpura-azul
- 📦 Formulario centrado en una tarjeta blanca con sombra
- 🎨 Colores coherentes (#667eea, #764ba2)
- ⚡ Transiciones suaves en inputs y botones
- 📱 Diseño responsivo
- ♿ Atributos de accesibilidad mejorados


# Práctica 1: Formulario Dinámico en JavaScript

## Descripción
Página web simple con un formulario que captura datos y los muestra dinámicamente sin recargar la página.

## Funcionalidades
- **Formulario:** 3 campos (nombre, edad, correo)
- **Validación:** Verifica que los campos no estén vacíos
- **Mostrar datos:** Despliega los datos ingresados en la página
- **Limpiar:** Borra los datos y el formulario
- **Console:** Los datos se registran en la consola del navegador (F12)

## Código HTML
```html
<input type="text" id="nombre" placeholder="Nombre">
<input type="number" id="edad" placeholder="Edad">
<input type="email" id="correo" placeholder="Correo">
<button onclick="enviar()">Enviar</button>
<button onclick="limpiar()">Limpiar</button>
```

## Código JavaScript

### Función Enviar
```javascript
function enviar() {
    let nombre = document.getElementById('nombre').value;
    let edad = document.getElementById('edad').value;
    let correo = document.getElementById('correo').value;
    
    if (nombre === '' || edad === '' || correo === '') {
        alert('Todos los campos son obligatorios');
        return;
    }
    
    let resultado = document.getElementById('resultado');
    resultado.innerHTML = `<h2>Datos enviados:</h2>
        <p><strong>Nombre:</strong> ${nombre}</p>
        <p><strong>Edad:</strong> ${edad}</p>
        <p><strong>Correo:</strong> ${correo}</p>`;
    resultado.style.display = 'block';
    
    console.log({nombre, edad, correo});
}
```

### Función Limpiar
```javascript
function limpiar() {
    document.getElementById('nombre').value = '';
    document.getElementById('edad').value = '';
    document.getElementById('correo').value = '';
    document.getElementById('resultado').style.display = 'none';
}
```

## Cómo usar
1. Abre `web.html` en el navegador
2. Completa los 3 campos
3. Haz clic en "Enviar"
4. Los datos aparecen en la página
5. Haz clic en "Limpiar" para borrar todo

## Validación
- Si algún campo está vacío, aparece un alert
- Los datos solo se muestran si todos los campos tienen información

## Información en Consola
Abre la consola (F12) en el navegador para ver los datos registrados con `console.log()`

## Líneas de código
- **Total:** 47 líneas
- **HTML:** 15 líneas
- **CSS:** 7 líneas
- **JavaScript:** 25 líneas

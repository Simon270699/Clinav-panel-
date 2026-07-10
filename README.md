# Clinavé · Centro de control

Panel de control de la tienda: dashboard, pedidos, embudo web, contabilidad y reportes de marketing.

---

## Cómo publicarlo para compartirlo con tu socio (5 minutos)

### Paso 1 — Crea la cuenta y el repositorio

1. Entra en **https://github.com** y crea una cuenta (o inicia sesión).
2. Arriba a la derecha pulsa el **+** → **New repository**.
3. Rellena:
   - **Repository name:** `clinave-panel`
   - Marca **Public** (necesario para que GitHub Pages sea gratis).
   - No marques nada más.
4. Pulsa **Create repository**.

### Paso 2 — Sube los archivos

1. En la página que aparece, pulsa el enlace **uploading an existing file**.
2. Arrastra **`index.html`** (y este `README.md` si quieres) a la zona de subida.
3. Abajo pulsa el botón verde **Commit changes**.

### Paso 3 — Activa GitHub Pages

1. En el repositorio, pestaña **Settings** (arriba).
2. Menú izquierdo → **Pages**.
3. En *Source*, selecciona **Deploy from a branch**.
4. En *Branch*, elige **main** y carpeta **/ (root)**. Pulsa **Save**.
5. Espera 1-2 minutos y **recarga la página**.

### Paso 4 — Copia el enlace

Arriba aparecerá algo como:

```
https://TU-USUARIO.github.io/clinave-panel/
```

**Ese es el enlace que le pasas a tu socio.** Funciona desde móvil y ordenador, sin instalar nada.

---

## Cómo actualizar la web cuando haya datos nuevos

1. Entra en tu repositorio en GitHub.
2. Pulsa sobre el archivo `index.html`.
3. Pulsa el icono del **lápiz** (Edit) → o mejor: **Add file → Upload files** y sube el `index.html` nuevo (sobrescribe el anterior).
4. **Commit changes**. En un minuto el enlace muestra la versión nueva.

---

## Cosas importantes que debes saber

- **El repositorio es público.** Cualquiera con el enlace puede ver la web. Los datos de pedidos (nombres de clientes, teléfonos, emails) estarían visibles para quien encuentre la URL.
  - Si eso te preocupa, tienes dos alternativas:
    - **GitHub Pages con repo privado:** requiere plan de pago (GitHub Pro).
    - **Netlify Drop** (https://app.netlify.com/drop): arrastras el archivo y te da un enlace con nombre aleatorio, difícil de adivinar. Más rápido y no necesita cuenta para la primera subida.
- **Cada navegador guarda sus propios cambios.** Si tu socio añade un tracking o un gasto, se guarda solo en su navegador, no en el tuyo. Para compartir el estado usad **Ajustes → Exportar datos / Importar datos**.
- **Los datos precargados** llegan hasta el pedido **#1061** (10 de julio de 2026) y el gasto de Meta del 1 al 10 de julio.

---

## Secciones de la app

| Sección | Qué contiene |
|---|---|
| **Dashboard** | Facturación, beneficio neto, pedidos, conversión y gráfico diario |
| **Pedidos** | Listado con cliente, tracking editable, COGS por pedido y beneficio |
| **Embudo web** | Sesiones → carrito → checkout → compra, caídas, ofertas, AOV |
| **Contabilidad** | Cascada completa, gasto publicitario diario y rentabilidad día a día |
| **Klaviyo · SMS · WhatsApp** | Subida de capturas y comparativa de canales |
| **Ajustes** | Tipos de cambio, fees, COGS y exportar/importar datos |

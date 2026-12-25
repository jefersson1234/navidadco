# Tarjeta de Navidad para Cory ✦

Proyecto estático listo para desplegar en **Vercel** en menos de 1 minuto (sin build ni dependencias).

## Estructura
- `index.html` — Página principal que sirve Vercel (incluye la tarjeta interactiva, vista previa para WhatsApp/redes y favicon de estrella dorada).
- `vercel.json` — Configuración de URLs limpias, alias `/cory` y cabeceras básicas.

## Cómo subirla a Vercel

### Opción 1: Por terminal (la más rápida)
Abre PowerShell en esta carpeta y ejecuta:

```powershell
npx vercel
```

Cuando te pregunte las opciones, presiona **Enter** para aceptar los valores por defecto (el framework se detecta como sitio estático automáticamente). Al final te dará un enlace listo para compartir con Cory.

Para publicarla en la URL definitiva de producción:

```powershell
npx vercel --prod
```

### Opción 2: Con GitHub (sin usar terminal para desplegar)
1. Sube esta carpeta a un repositorio en GitHub.
2. Entra a [vercel.com/new](https://vercel.com/new), inicia sesión e importa el repositorio.
3. Deja *Framework Preset* en **Other**, sin comando de build, y haz clic en **Deploy**.
4. ¡Listo! Podrás enviarle el enlace (por ejemplo `tu-proyecto.vercel.app` o `tu-proyecto.vercel.app/cory`).

## Personalización rápida
Para cambiar la firma o el texto, edita `index.html` (busca `"Querida Cory,"` o `"Siempre deseándote lo mejor"`).

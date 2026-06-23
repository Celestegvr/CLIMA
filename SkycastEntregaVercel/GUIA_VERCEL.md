# Guia para publicar Skycast en Vercel

## Que se puede subir a Vercel

El frontend React/Vite se puede subir directamente a Vercel.

El backend actual usa Express y SQL Server local. Ese backend no debe depender de `localhost` si el frontend ya esta publicado, porque Vercel no puede entrar a la base de datos instalada en tu PC.

## Opcion recomendada para la entrega

1. Publicar el frontend en Vercel.
2. Publicar el backend en Render, Railway, Azure App Service o una maquina publica.
3. Usar una base SQL Server accesible desde internet, por ejemplo Azure SQL Database.
4. En Vercel configurar la variable:

```env
VITE_API_URL=https://tu-backend-publico.com/api
```

## Configuracion de Vercel para el frontend

En Vercel:

- Framework Preset: `Vite`
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`
- Root Directory: `kycast-frontend-MSave-main`

Variable de entorno para pruebas locales:

```env
VITE_API_URL=http://localhost:3001/api
```

Variable de entorno para produccion:

```env
VITE_API_URL=https://tu-backend-publico.com/api
```

## Pasos

1. Sube el proyecto a GitHub.
2. Entra a Vercel y selecciona `Add New Project`.
3. Importa el repositorio.
4. En `Root Directory`, selecciona `kycast-frontend-MSave-main`.
5. Agrega la variable `VITE_API_URL`.
6. Despliega.

## Importante

Si `VITE_API_URL` apunta a `http://localhost:3001/api`, funcionara solo en tu computadora. Para que funcione en Vercel, debe apuntar a un backend publicado en internet.

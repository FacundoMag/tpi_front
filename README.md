# SouthernEscapes - Frontend

Trabajo práctico integral (2024) para el título de Técnico Programador. Desarrollo grupal de 4 integrantes: [L7ONEL](https://github.com/L7ONEL), [KevinV86](https://github.com/KevinV86), [FacundoMag](https://github.com/FacundoMag) y [luclas123](https://github.com/luclas123).

Este repositorio contiene el frontend de **SouthernEscapes**, una plataforma de alquiler y publicación de propiedades (al estilo Airbnb).

## Funciones principales

- Registro e inicio de sesión de usuarios.
- Búsqueda y visualización de propiedades, con filtros.
- Vista de detalle de una propiedad (datos, servicios extra y reseñas).
- Publicación de una nueva propiedad, con carga de imágenes.
- Edición de propiedades propias.
- Listado de "Mis propiedades" y sus reservaciones.
- Listado de "Mis reservaciones".
- Favoritos: marcar y ver propiedades favoritas.
- Flujo de reserva con pago simulado (formulario de tarjeta sin integración con pasarela real, calendario y confirmación).
- Edición del perfil de usuario.

## Stack

- React 18
- Vite
- Wouter (ruteo)
- Axios
- Bootstrap 5 / Bootstrap Icons / Font Awesome
- React Toastify
- ESLint

## Cómo correrlo localmente

1. Instalar dependencias:
   ```
   npm install
   ```
2. Este proyecto no usa variables de entorno: la URL de la API del backend está hardcodeada como `http://localhost:4001` en el código, por lo que el backend ([tpi_back](https://github.com/FacundoMag/tpi_back)) debe estar corriendo en ese puerto.
3. Ejecutar en modo desarrollo:
   ```
   npm run dev
   ```

## Repositorio relacionado

Backend: [tpi_back](https://github.com/FacundoMag/tpi_back)

# byma-ai-app

## Descripción del proyecto

Aplicación web **Next.js + Firebase** que hoy replica la plantilla “Base App” (autenticación, dashboard, UI con Tailwind y shadcn/ui). El nombre de carpeta apunta a un producto **BYMA AI** cuyas pantallas y reglas de negocio específicas aún pueden estar en desarrollo.

## Problema que resuelve

Entrega una base de producto web lista para iterar (usuarios, datos en Firebase, patrones de app) sin partir de cero; cuando se complete la vertical BYMA, el mismo stack servirá para exponer esa funcionalidad sin cambiar de arquitectura base.

## Stack

- Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui  
- Firebase (Auth, Firestore, Storage), TanStack Query, Zustand, React Hook Form + Zod  

## Requisitos

- Node.js LTS  

## Instalación

```bash
npm install
npm run dev
```

También: `npm run build`, `npm run start`, `npm run lint`, `npm run format`.

## Variables de entorno

Copiá [`.env.local.example`](.env.local.example) a `.env.local` y completá las claves `NEXT_PUBLIC_FIREBASE_*` y la URL de la app.

## Más documentación en el repo

Archivos como `GETTING_STARTED.md` o `PROJECT_SUMMARY.md` describen la plantilla genérica; pueden no coincidir con el nombre final del producto.

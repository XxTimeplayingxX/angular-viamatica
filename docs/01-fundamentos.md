# Fundamentos de Angular 22
Angular es un framework de TypeScript para construir aplicaciones web mediante componentes, templates, DI y routing. SPA: la navegación cambia vistas sin recargar todo el documento.
## Entorno
Consultar la matriz oficial https://angular.dev/reference/versions antes de instalar Node y TypeScript. Ejecutar node -v, npm -v, npx @angular/cli@22 version. Crear un proyecto con npx @angular/cli@22 new stock-app --standalone --routing --style=css. Ejecutar npm start, npx ng test y npx ng build. Registrar package-lock.json.
## Arquitectura
main.ts inicia bootstrapApplication; app.config.ts registra providers; app.routes.ts define rutas. Los componentes standalone importan directamente sus dependencias. Angular 22 usa OnPush por defecto; explicar notificaciones de cambios y zoneless. Signals complementarios, no obligatorios para el store del temario; RxJS sigue siendo útil para flujos asíncronos.
## Tailwind
La instalación v4 usa PostCSS y @import "tailwindcss"; tailwind.config.js no es obligatorio en v4. No mezclar instrucciones v3 y v4. https://tailwindcss.com/docs/installation/framework-guides/angular
## ng-icons
Consultar https://github.com/ng-icons/ng-icons y comprobar peerDependencies antes de instalar. Importar NgIcon y registrar únicamente los iconos necesarios con provideIcons.
## Referencias
https://angular.dev/overview
https://angular.dev/reference/versions
https://angular.dev/guide/components
https://angular.dev/guide/zoneless
https://github.com/angular/angular/releases

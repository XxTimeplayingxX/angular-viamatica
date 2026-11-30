# Pruebas en Angular
Vitest es el runner predeterminado en proyectos nuevos modernos. TestBed configura el entorno Angular, fixture representa el componente y su vista. 
- Unitarias: lógica aislada.
- Integración: interacción entre componente, template y dependencias.
- E2E: flujo de usuario completo (por ejemplo Playwright, instalación aparte).
Usar Arrange, Act, Assert. Probar resultados visibles, no detalles internos. Ejecutar npx ng test --watch=false y npx ng build.
## Casos del laboratorio
1. Stock inicial visible.
2. Incrementar con clic.
3. Botón deshabilitado cuando stock es cero.
4. Filtrar por nombre, mostrar estado vacío.
5. Output del hijo recibe ID correcto (extensión).
6. Destruir componente y comprobar limpieza cuando aplique.
## Ejemplo
```ts
import { TestBed } from '@angular/core/testing';
import { describe, it, expect } from 'vitest';
import { StockCard } from './stock-card';
describe('StockCard', () => {
  it('incrementa mediante la interfaz', async () => {
    await TestBed.configureTestingModule({ imports: [StockCard] }).compileComponents();
    const fixture = TestBed.createComponent(StockCard);
    await fixture.whenStable();
    const button: HTMLButtonElement = fixture.nativeElement.querySelector('button');
    button.click();
    await fixture.whenStable();
    expect(fixture.nativeElement.querySelector('p').textContent).toContain('1');
  });
});
```
Ejemplo asociado a labs/02-componentes/README.md; no ejecutado todavía.
https://angular.dev/guide/testing
https://angular.dev/guide/testing/components-basics

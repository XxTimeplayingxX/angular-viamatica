# Laboratorio: tarjeta de stock
Crear un proyecto Angular 22 mediante CLI y agregar un archivo stock-card.ts en src/app.
```ts
import { Component } from '@angular/core';
@Component({
  selector: 'app-stock-card',
  template: `
    <h2>{{ name }}</h2>
    <p>Stock: {{ stock }}</p>
    <button (click)="add()">Agregar</button>
    <button [disabled]="stock === 0" (click)="remove()">Retirar</button>
    @if (stock === 0) { <span>Agotado</span> }
  `
})
export class StockCard {
  name = 'Monitor';
  stock = 0;
  add() { this.stock++; }
  remove() { if (this.stock > 0) this.stock--; }
}
```
Importar StockCard en el componente raíz y colocar <app-stock-card /> en su template.
## Ejercicios
1. Añadir clases Tailwind si está configurado.
2. Agregar precio y mostrarlo mediante interpolación.
3. Crear un listado de productos y usar @for (product of products; track product.id).
4. Importar FormsModule y añadir un input de búsqueda con [(ngModel)].
5. Extraer tarjeta reutilizable con input.required y output.
6. Añadir la prueba de docs/03-testing.md como stock-card.spec.ts.
## Criterios
No permitir stock negativo, mostrar agotado, filtrar correctamente, conservar identidad de elementos y pasar pruebas.

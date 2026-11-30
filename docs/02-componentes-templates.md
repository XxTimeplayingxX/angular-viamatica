# Bloque 2 — Componentes y templates
## Objetivos
Crear componentes reutilizables, interpretar el flujo de datos y verificar comportamientos.
## Tema 5 (3 h)
30 min repaso, 45 min demostración, 60 min laboratorio, 30 min revisión, 15 min preguntas. Un componente combina clase, template y metadatos. El selector permite usarlo en otro template; imports declara sus dependencias. Standalone es el modelo moderno. Un componente de UI recibe datos y emite intenciones; no debería conocer todos los detalles del backend.
## Tema 6 (4 h)
45 min interpolación y property binding, 45 min eventos, 45 min ngModel, 45 min lifecycle, 60 min práctica. 
- Interpolación {{ name }}: texto calculado a partir del estado.
- Property binding [disabled]="stock === 0": asigna una propiedad del DOM.
- Event binding (click)="add()": ejecuta lógica ante un evento.
- Two-way [(ngModel)]="search": combina lectura y escritura; importa FormsModule.
- ngOnChanges responde a cambios de inputs; ngOnInit inicializa una vez; ngAfterViewInit permite acceder a la vista inicializada; ngOnDestroy limpia recursos.
- No ejecutar cálculos costosos ni efectos secundarios en templates.
## Tema 7 (3 h, propuesta)
45 min @if/@for/@switch; 45 min inputs y outputs; 60 min laboratorio; 30 min pruebas. Usar track product.id para identidad estable. Comparar @Input/@Output con input()/output(). Los inputs son datos del padre, los outputs notifican eventos; evitar mutar objetos recibidos.
## Preguntas
¿Por qué [disabled]="false" no equivale a disabled="false"? ¿Qué diferencia hay entre constructor y ngOnInit? ¿Por qué track por ID? ¿Qué provoca la actualización de un componente OnPush?
## Referencias
https://angular.dev/guide/templates/binding
https://angular.dev/guide/templates/control-flow
https://angular.dev/guide/components/lifecycle
https://angular.dev/guide/components/inputs
https://angular.dev/guide/components/outputs

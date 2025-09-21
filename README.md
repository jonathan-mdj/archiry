# Home Hunting - Catálogo de Productos de Tiro con Arco

## Descripción
Aplicación web desarrollada con Angular que presenta un catálogo de productos para tiro con arco, incluyendo arcos, flechas y accesorios. La aplicación utiliza PrimeNG para la interfaz de usuario y está diseñada con un tema personalizado basado en colores naturales.

## Tecnologías Utilizadas

### Versiones Principales
- **Node.js**: `v20.19.5`
- **NPM**: `10.8.2`
- **Angular**: `^19.2.0`
- **Angular CLI**: `^19.2.15`
- **PrimeNG**: `^19.1.4`
- **PrimeNG Themes**: `^20.1.2`
- **PrimeIcons**: `^7.0.0`
- **TypeScript**: `~5.7.2`

### Dependencias Principales
- **@angular/router**: `^19.2.0` - Para navegación entre componentes
- **@angular/forms**: `^19.2.0` - Para formularios reactivos
- **rxjs**: `~7.8.0` - Para programación reactiva
- **zone.js**: `~0.15.0` - Para detección de cambios

## Instalación y Configuración

### Prerrequisitos
- Node.js v20.19.5 o superior
- NPM 10.8.2 o superior
- Angular CLI v19.2.15 o superior

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone <url-del-repositorio>
   cd arquery
   ```

2. **Instalar dependencias del proyecto raíz**
   ```bash
   npm install
   ```

3. **Navegar al directorio frontend**
   ```bash
   cd front
   ```

4. **Instalar dependencias del frontend**
   ```bash
   npm install
   ```

5. **Verificar instalación**
   ```bash
   ng version
   ```

## Ejecutar la Aplicación

### Desarrollo
```bash
# Desde el directorio front/
ng serve
```

La aplicación estará disponible en: `http://localhost:4200`

### Build de Producción
```bash
# Desde el directorio front/
ng build --configuration production
```

Los archivos compilados se generarán en: `front/dist/front/browser/`

## Estructura del Proyecto

```
arquery/
├── front/                          # Aplicación Angular
│   ├── src/
│   │   ├── app/
│   │   │   ├── dashboard/          # Componente Dashboard
│   │   │   │   ├── dashboard.component.ts
│   │   │   │   ├── dashboard.component.html
│   │   │   │   ├── dashboard.component.css
│   │   │   │   └── dashboard.component.spec.ts
│   │   │   ├── gratitude/          # Componente Gratitud
│   │   │   │   ├── gratitude.component.ts
│   │   │   │   ├── gratitude.component.html
│   │   │   │   ├── gratitude.component.css
│   │   │   │   └── gratitude.component.spec.ts
│   │   │   ├── login/              # Componente Login
│   │   │   │   ├── login.component.ts
│   │   │   │   ├── login.component.html
│   │   │   │   ├── login.component.css
│   │   │   │   └── login.component.spec.ts
│   │   │   ├── products/           # Componente Productos
│   │   │   │   ├── products.component.ts
│   │   │   │   ├── products.component.html
│   │   │   │   ├── products.component.css
│   │   │   │   └── products.component.spec.ts
│   │   │   ├── register/           # Componente Registro
│   │   │   │   ├── register.component.ts
│   │   │   │   ├── register.component.html
│   │   │   │   ├── register.component.css
│   │   │   │   └── register.component.spec.ts
│   │   │   ├── shopping-cart/      # Componente Carrito
│   │   │   │   ├── shopping-cart.component.ts
│   │   │   │   ├── shopping-cart.component.html
│   │   │   │   ├── shopping-cart.component.css
│   │   │   │   └── shopping-cart.component.spec.ts
│   │   │   ├── app.component.ts    # Componente principal
│   │   │   ├── app.component.html
│   │   │   ├── app.component.css
│   │   │   ├── app.config.ts       # Configuración de la app
│   │   │   └── app.routes.ts       # Rutas de la aplicación
│   │   ├── assets/
│   │   │   └── images/             # Imágenes del proyecto
│   │   ├── index.html              # Página principal
│   │   ├── main.ts                 # Punto de entrada
│   │   └── styles.css              # Estilos globales
│   ├── public/                     # Archivos públicos
│   │   ├── Imagen de logo de diana.png
│   │   ├── Imagen de logo de arco.png
│   │   ├── Imagen de logo de carcag.png
│   │   ├── Gratitud- sin fondo.png
│   │   ├── image.png
│   │   ├── aprobar.png
│   │   ├── Arquero sin fondo.png
│   │   ├── carrito-de-compras.png
│   │   └── favicon.ico
│   ├── dist/                       # Build de producción
│   ├── node_modules/               # Dependencias
│   ├── angular.json                # Configuración Angular CLI
│   ├── package.json                # Dependencias del frontend
│   ├── package-lock.json
│   ├── tsconfig.json               # Configuración TypeScript
│   ├── tsconfig.app.json
│   ├── tsconfig.spec.json
│   └── README.md
├── node_modules/                   # Dependencias del proyecto raíz
├── package.json                    # Dependencias del proyecto raíz
├── package-lock.json
└── README.md                       # Este archivo
```

## Componentes de la Aplicación

### 1. **Products** (`/products`)
- Catálogo principal de productos
- Navegación por categorías (Arcos, Flechas, Accesorios)
- Grid responsivo de productos con tarjetas
- Botones de compra y añadir al carrito

### 2. **Login** (`/login`)
- Formulario de inicio de sesión
- Campos: email y contraseña
- Navegación a registro

### 3. **Register** (`/register`)
- Formulario de registro de usuarios
- Campos: nombre, email, contraseña, confirmación
- Validaciones de formulario

### 4. **Dashboard** (`/dashboard`)
- Panel de usuario logueado
- Dropdown con información del usuario
- Acceso a productos y funciones de usuario

### 5. **Shopping Cart** (`/cart`)
- Carrito de compras
- Lista de productos seleccionados
- Total y confirmación de compra

### 6. **Gratitude** (`/gratitude`)
- Página de agradecimiento post-compra
- Mensaje de confirmación
- Navegación de vuelta al catálogo

## Paleta de Colores

```css
:root {
  --background-green: #2E3E1E;  /* Verde fondo principal */
  --background-while: #ffffff;  /* Blanco */
  --btn-orange: #C14A09;        /* Naranja botones */
  --btn-brown: #2F1F1A;         /* Marrón header */
}
```

## Rutas de la Aplicación

```typescript
const routes: Routes = [
  { path: '', redirectTo: '/products', pathMatch: 'full' },
  { path: 'products', component: ProductsComponent },
  { path: 'login', component: LoginComponent },
  { path: 'register', component: RegisterComponent },
  { path: 'gratitude', component: GratitudeComponent },
  { path: 'cart', component: ShoppingCartComponent },
  { path: 'dashboard', component: DashboardComponent },
  { path: '**', redirectTo: '/products' }
];
```

## Características Responsivas

- **Desktop**: Grid de productos en fila horizontal
- **Tablet**: Grid adaptativo con 2-3 columnas
- **Mobile**: Grid de 1 columna con navegación optimizada
- **Breakpoints**: 360px, 480px, 768px, 900px

## Scripts Disponibles

```bash
# Desarrollo
npm start                    # ng serve
npm run build               # ng build
npm run watch              # ng build --watch
npm test                   # ng test

# Producción
ng build --configuration production
```

## Solución de Problemas

### Error de símbolo @ en emails
Si encuentras errores relacionados con el símbolo @ en los templates, asegúrate de usar la entidad HTML `&#64;` en lugar de `@`.

### Problemas de estilos PrimeNG
Los estilos personalizados utilizan `::ng-deep` y `!important` para sobrescribir los estilos por defecto de PrimeNG.

### Problemas de compilación
```bash
# Limpiar caché
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

## Notas de Desarrollo

- La aplicación está configurada para desarrollo visual únicamente
- Las funcionalidades de autenticación están preparadas pero no implementadas
- Los productos son estáticos (mock data)
- El diseño es completamente responsivo
- Utiliza PrimeNG para componentes de UI

## Contribución

1. Fork el proyecto
2. Crear una rama para la nueva funcionalidad (`git checkout -b feature/nueva-funcionalidad`)
3. Commit los cambios (`git commit -am 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Crear un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

---

**Desarrollado usando Angular 19 y PrimeNG**

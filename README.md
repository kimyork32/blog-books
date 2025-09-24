# Arquitectura de Front-End en Capas

Ejemplo de implementación de la arquitectura en capas para un proyecto front-end.

### Capas

- Entidad
- Aplicación
- Presentación
- Infraestructura

### Flujo de dependencias entre capas

Presentación -> Aplicación -> Entidad <- Infraestructura

### 1. Entidad

Representa las entidades específicas del dominio de la aplicación. Encapsula las estructuras de datos y operaciones fundamentales del dominio.  
En una aplicación React, esta capa podría incluir clases o funciones que definan entidades y sus comportamientos relacionados, como Usuario, Producto u Orden.

### 2. Aplicación

La capa de aplicación contiene la lógica de negocio y sirve de intermediaria entre la capa de presentación y la de entidad. Contiene la funcionalidad principal de la aplicación y casos de uso específicos, como procesamiento de datos, validación y reglas de negocio.  
Esta capa interactúa con la capa de presentación para recibir entradas y datos del usuario, procesándolos mediante la lógica de negocio.  

Otras cosas que puedes incluir en la capa de aplicación:

- Custom hooks para casos de uso específicos.
- Configuración de almacenamiento global como Redux o Mobx.
- Efectos secundarios, como thunks asíncronos, redux-saga, etc.

### 3. Presentación

La capa de presentación es la interfaz de usuario (UI). Está compuesta por componentes que se encargan de renderizar la interfaz y manejar las interacciones del usuario.  
El objetivo principal de esta capa es mostrar datos a los usuarios y recolectar sus entradas.  
La capa de presentación **no debe contener lógica de negocio**; en su lugar, delega tareas a la capa de aplicación para su procesamiento.  

Otras cosas que puedes incluir en la capa de presentación:

##### ./src/presentation/components

Bloques básicos para la UI, separados en 5 tipos según el principio de Atomic Design.  
Flujo de dependencias:

pages -> templates -> organisms -> molecules -> atoms

1. `atoms` – Primer tipo de componentes reutilizables de UI
   - Dependen solo de props.
   - Controlados (en la mayoría de los casos; intenta siempre que sean controlados).
   - No pueden depender de otros átomos reutilizables del mismo nivel.

2. `molecules` – Segundo tipo de componentes reutilizables de UI
   - Pueden tener estado interno.
   - Solo pueden componerse de `atoms`.
   - No pueden depender de otras moléculas reutilizables del mismo nivel.

3. `organisms` – Tercer tipo de componentes reutilizables de UI
   - Pueden ser independientes de las props entrantes y realizar tareas específicas.
   - Pueden componerse de `atoms` y `molecules`.
   - No pueden depender de otros organismos reutilizables del mismo nivel.

4. `templates` – Cuarto tipo de componentes reutilizables de UI
   - Pueden componerse de `atoms`, `molecules` u `organisms`.
   - No pueden depender de otros templates reutilizables del mismo nivel.

5. `pages` – Quinto tipo de componentes reutilizables de UI
   - Pueden componerse de cualquiera de los tipos anteriores.
   - Punto de entrada principal para las rutas.
   - No pueden depender de otras páginas reutilizables del mismo nivel.

Cada componente de estas capas puede replicar la misma lógica de capas si es necesario.  
Por ejemplo, una página puede incluir sus propios `atoms` que solo se usarán en el contexto de esa página. En este caso, esos átomos pueden importarse desde `src/presentation/components/atoms`, ya que la página es una abstracción más alta sobre los átomos globales reutilizables.  
Por ejemplo, revisa `presentation/components/pages/Books`. Se puede ver la misma implementación de capas que dentro de `presentation/components`.

Dale prioridad a los componentes de características locales sobre los globales.  
Esto significa que debes desarrollar una funcionalidad desde la perspectiva del aislamiento primero y colocar cada componente en el contexto de esta funcionalidad.  
Y solo si los componentes de la funcionalidad son necesarios globalmente, muévelos a la carpeta correspondiente de componentes globales.

### 4. Infraestructura

La capa de infraestructura se encarga de servicios externos, almacenamiento de datos y comunicación en red.  
Esto incluye APIs, bases de datos o cualquier recurso externo con el que la aplicación necesite interactuar.  
Los componentes de la capa de aplicación se comunican con la capa de infraestructura para obtener datos de APIs, guardar información en bases de datos o realizar otras operaciones externas.  

Otras cosas que puedes incluir en la capa de infraestructura:

- Clientes de API o wrappers que encapsulen la lógica para hacer solicitudes y manejar respuestas.
- Implementaciones para autenticación y autorización de usuarios, incluyendo integración con proveedores como OAuth, JWT (JSON Web Tokens), etc.
- Implementaciones de mecanismos de cache para mejorar el rendimiento.
- Código para manejar la configuración de la aplicación y variables de entorno, facilitando la adaptación a distintos entornos (desarrollo, staging, producción).
- Implementaciones para recolectar datos de uso de la aplicación, seguimiento de errores y monitoreo de rendimiento.

## Inicialización del proyecto

1. `pnpm install`
2. `cd server && pnpm start`
3. `pnpm dev`

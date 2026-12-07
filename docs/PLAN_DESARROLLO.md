# Documentación Técnica y Plan de Desarrollo por Sprints — NOELY SWEET

**Proyecto:** NOELY SWEET — Aplicación móvil para la venta y reserva de porciones de pasteles  
**Responsable:** Noely Fuentes  
**Institución:** Instituto Tecnológico Alberto Enríquez — Carrera: Desarrollo de Software  
**Base normativa y metodológica:**  
- *Formato de Propuesta de Desarrollo de App Móvil (`NOELY SWEET`)*  
- *Guía de investigación y aprendizaje autónomo: App móvil multiplataforma con React Native y Expo* (`Expo SDK 58`, `React Native 0.88`, `Expo Router`)  

---

## 1. Resumen Ejecutivo y Alineación Técnica

Este documento define la arquitectura técnica, el modelo de datos, la estructura de pantallas y la planificación ágil por sprints (7 semanas) para construir **NOELY SWEET**, integrando los requisitos funcionales de la propuesta de negocio con las prácticas de ingeniería, arquitectura en 3 capas, entregables y rúbrica de evaluación de la guía académica.

### 1.1 Estado Base del Repositorio

El proyecto ya cuenta con la inicialización de Expo verificada en `package.json`, `app.json` y `tsconfig.json`:

| Componente | Versión / Configuración actual | Propósito en el proyecto |
| :--- | :--- | :--- |
| **Expo SDK** | `~58.1.1` | Plataforma y módulos nativos compatibles con SDK 58 |
| **React / React Native** | `19.3.0` / `0.88.1` | Renderizado de componentes nativos (Nueva Arquitectura) |
| **Expo Router** | `~58.0.34` | Navegación basada en archivos dentro de `src/app/` |
| **TypeScript** | `~6.0.3` (`strict: true`) | Tipado estático de modelos, datos y rutas (`typedRoutes: true`) |
| **Alias de importación** | `@/* -> ./src/*`, `@/assets/* -> ./assets/*` | Importaciones limpias independientes de la profundidad |
| **React Compiler** | `experiments.reactCompiler: true` | Optimización automática de renderizado en `app.json` |

### 1.2 Matriz de Alineación Propuesta vs. Guía

| Dimensión | Propuesta `NOELY SWEET` | Guía de Aprendizaje Autónomo | Decisión Técnica Adoptada |
| :--- | :--- | :--- | :--- |
| **Frontend móvil** | React Native + JavaScript | React Native 0.88 + Expo SDK 58 + Expo Router + TS/JS | Se desarrolla en Expo SDK 58 con Expo Router en `src/app/` y TypeScript. |
| **Persistencia y Backend** | Node.js + MySQL | Capas `data/` y `lib/` + `AsyncStorage` | Sprints 1–3 operan con datos locales y `AsyncStorage` (offline-first); Sprint 4 integra la API REST en Node.js + MySQL mediante `src/lib/api.ts`. |
| **Pantallas principales** | Catálogo, Detalles, Filtros de búsqueda, Perfil/Pedidos (+ Reservas y Favoritos) | Navegación por pestañas en `(tabs)/` + rutas en Stack | 4 pestañas en `src/app/(tabs)/` (`index`, `buscar`, `reservas`, `perfil`) + ruta dinámica `src/app/pastel/[id].tsx`. |
| **Diseño visual** | Colores suaves: rosado, celeste, crema y blanco | `StyleSheet` + Flexbox (+ `useColorScheme` opcional) | Sistema de tokens en `src/constants/theme.ts` con paleta pastel de repostería. |
| **Cronograma** | 7 semanas (6 bloques) | 4 h investigación + 8 h práctica + EAS + Entregables | 7 Sprints de 1 semana (Sprint 0 al Sprint 6). |

---

## 2. Arquitectura Técnica del Sistema

### 2.1 Arquitectura en 3 Capas (Adaptada a `src/`)

Siguiendo la regla de desacoplamiento de la guía, **las pantallas nunca acceden directamente al almacenamiento, hardware ni red**; consumen funciones de `src/data/` y `src/lib/`.

```mermaid
flowchart TD
    subgraph C1["Capa 1: Presentación y Rutas (src/app/ y src/components/)"]
        R0["_layout.tsx (Stack raíz + ThemeProvider)"]
        T0["(tabs)/_layout.tsx (Barra de pestañas)"]
        T1["(tabs)/index.tsx (Inicio / Catálogo)"]
        T2["(tabs)/buscar.tsx (Filtros y Búsqueda)"]
        T3["(tabs)/reservas.tsx (Reservas activas)"]
        T4["(tabs)/perfil.tsx (Perfil, Pedidos y Favoritos)"]
        D1["pastel/[id].tsx (Detalle de porción e ingredientes)"]
    end

    subgraph C2["Capa 2: Datos, Estado y Lógica (src/data/ y src/lib/)"]
        DT["src/data/pasteles.ts (Catálogo semilla y tipos)"]
        ST["src/lib/storage.ts (Persistencia local AsyncStorage)"]
        API["src/lib/api.ts (Cliente HTTP hacia Node.js + MySQL)"]
    end

    subgraph C3["Capa 3: Módulos Expo y Servicios Externos"]
        AS["@react-native-async-storage/async-storage"]
        HP["expo-haptics"]
        IM["expo-image"]
        OP["Opcional reto: expo-location + react-native-maps"]
        BE["Backend Node.js + Express + MySQL"]
    end

    C1 --> C2
    ST --> AS
    C1 --> HP
    C1 --> IM
    C1 -.-> OP
    API --> BE
```

### 2.2 Estructura de Carpetas Objetivo

```text
NOELY-SWEET/
├── docs/
│   └── PLAN_DESARROLLO.md        # Este documento técnico
├── investigacion.md              # 12 respuestas de investigación guiada (Sección 3 de la guía)
├── bitacora-errores.md           # Registro de fallos, causas y soluciones
├── eas.json                      # Perfiles de compilación EAS Build (preview APK / production)
├── app.json                      # Nombre, esquema, splash, iconos y permisos
├── backend/                      # API Node.js + scripts MySQL (Sprint 4)
│   ├── sql/
│   │   ├── schema.sql
│   │   └── seed.sql
│   ├── src/
│   │   ├── config/db.js
│   │   ├── routes/
│   │   └── server.js
│   └── package.json
└── src/
    ├── app/
    │   ├── _layout.tsx           # Stack raíz
    │   ├── (tabs)/
    │   │   ├── _layout.tsx       # Tabs: Catálogo, Buscar, Reservas, Perfil
    │   │   ├── index.tsx         # Inicio / Catálogo
    │   │   ├── buscar.tsx        # Filtros por sabor, tipo y precio
    │   │   ├── reservas.tsx      # Apartado y confirmación de porciones
    │   │   └── perfil.tsx        # Datos de usuario, pedidos y favoritos
    │   └── pastel/
    │       └── [id].tsx          # Detalle de pastel, ingredientes y stock
    ├── components/
    │   ├── PastelCard.tsx        # Tarjeta reutilizable de pastel
    │   ├── FilterChips.tsx       # Selector de sabores, tipos y precios
    │   └── EmptyState.tsx        # Estado vacío reutilizable
    ├── constants/
    │   └── theme.ts              # Tokens de color (rosado, celeste, crema, blanco)
    ├── data/
    │   └── pasteles.ts           # Catálogo inicial y tipos TypeScript
    └── lib/
        ├── storage.ts            # Favoritos, reservas locales y perfil (AsyncStorage)
        └── api.ts                # Cliente REST con fallback local
```

### 2.3 Sistema Visual (Paleta Repostería)

Tokens base recomendados para `src/constants/theme.ts`:

| Token | Color Hex | Uso principal |
| :--- | :--- | :--- |
| `background` (Crema) | `#FFF8F0` | Fondo general de pantallas |
| `surface` (Blanco) | `#FFFFFF` | Tarjetas de producto, modales y formularios |
| `primary` (Rosado) | `#E91E63` / `#F48FB1` | Botones de reserva, tab activo, acentos |
| `primarySoft` (Rosado suave) | `#FCE4EC` | Badges de sabor, fondos destacados |
| `secondary` (Celeste) | `#81D4FA` / `#E1F5FE` | Etiquetas de porciones disponibles e info |
| `textPrimary` | `#3E2723` | Títulos y descripciones (contraste cálido) |
| `textSecondary` | `#6D4C41` | Subtítulos, ingredientes y fechas |
| `success` / `danger` | `#2E7D32` / `#C62828` | Estados de pedido y validaciones de stock |

### 2.4 Modelos de Datos

#### Contratos TypeScript (`src/data/pasteles.ts` y `src/lib/storage.ts`)

```ts
export type TipoPastel = 'Torta fría' | 'Bizcocho' | 'Cheesecake' | 'Tres leches';

export type Pastel = {
  id: string;
  nombre: string;
  sabor: string;
  tipo: TipoPastel;
  precioPorcion: number;
  porcionesDisponibles: number;
  ingredientes: string[];
  descripcion: string;
  imagen: string;
};

export type EstadoReserva = 'Pendiente' | 'Listo para retirar' | 'Entregado' | 'Cancelado';

export type Reserva = {
  id: string;
  pastelId: string;
  pastelNombre: string;
  cantidadPorciones: number;
  total: number;
  horarioRetiro: string;
  estado: EstadoReserva;
  fechaCreacion: string;
};

export type PerfilUsuario = {
  nombre: string;
  telefono: string;
  correo: string;
};
```

#### Esquema Relacional MySQL (`backend/sql/schema.sql`)

```sql
CREATE DATABASE IF NOT EXISTS noely_sweet CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE noely_sweet;

CREATE TABLE clientes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  telefono VARCHAR(20) NOT NULL,
  correo VARCHAR(120) UNIQUE,
  creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE pasteles (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(120) NOT NULL,
  sabor VARCHAR(60) NOT NULL,
  tipo VARCHAR(60) NOT NULL,
  precio_porcion DECIMAL(10,2) NOT NULL,
  porciones_disponibles INT NOT NULL DEFAULT 0,
  ingredientes TEXT NOT NULL,
  descripcion TEXT,
  imagen_url VARCHAR(255)
);

CREATE TABLE reservas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  cliente_id INT NOT NULL,
  horario_retiro VARCHAR(50) NOT NULL,
  estado ENUM('Pendiente', 'Listo para retirar', 'Entregado', 'Cancelado') DEFAULT 'Pendiente',
  total DECIMAL(10,2) NOT NULL,
  creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);

CREATE TABLE detalle_reserva (
  id INT AUTO_INCREMENT PRIMARY KEY,
  reserva_id INT NOT NULL,
  pastel_id INT NOT NULL,
  cantidad_porciones INT NOT NULL,
  precio_unitario DECIMAL(10,2) NOT NULL,
  FOREIGN KEY (reserva_id) REFERENCES reservas(id) ON DELETE CASCADE,
  FOREIGN KEY (pastel_id) REFERENCES pasteles(id)
);
```

---

## 3. Plan de Desarrollo por Sprints (7 Semanas)

### Sprint 0 (Semana 1): Organización, Investigación Guiada y Entorno
- **Alineación:** Propuesta (*Organización y planificación — 1 semana*) | Guía (*Secciones 3 y 4*).
- **Objetivo:** Completar la base teórica obligatoria, validar el entorno móvil y dejar instaladas las dependencias compatibles con Expo SDK 58.
- **Tareas:**
  1. Crear `investigacion.md` en la raíz respondiendo con palabras propias y citas oficiales (`docs.expo.dev`, `reactnative.dev`, `es.react.dev/learn`) las **12 preguntas** de los Bloques A, B, C y D de la guía.
  2. Verificar requisitos de entorno: Node.js 22+, VS Code (Expo Tools, ES7+ React snippets), cuenta gratuita en `expo.dev` y **Expo Go** en el celular.
  3. Instalar dependencias base mediante `npx expo install` (nunca `npm install` directo para paquetes nativos):
     ```bash
     npx expo install @react-native-async-storage/async-storage expo-haptics @expo/vector-icons
     ```
  4. Ajustar `app.json` (nombre `NOELY SWEET`, splash screen en tonos crema/rosado, configuración Android/iOS).
  5. Crear `bitacora-errores.md` para registrar incidencias desde el inicio.
  6. Validar arranque en dispositivo real con `npx expo start` (o `npx expo start --tunnel` si la red local bloquea el QR).
- **Criterios de Aceptación (DoD):**
  - `investigacion.md` completo con al menos 1 fuente oficial por respuesta.
  - App ejecutándose en Expo Go sin errores de compatibilidad de SDK.

---

### Sprint 1 (Semana 2): Diseño de Interfaz, Sistema de Tema y Navegación Base
- **Alineación:** Propuesta (*Elaboración del diseño — 1 semana*) | Guía (*Sección 6, Pasos 3 y 6*).
- **Objetivo:** Implementar la identidad visual pastel de NOELY SWEET, la estructura de rutas con Expo Router y los datos semilla.
- **Tareas:**
  1. Crear `src/constants/theme.ts` con la paleta rosado, celeste, crema y blanco.
  2. Crear `src/data/pasteles.ts` con los tipos TypeScript y al menos 6–8 pasteles de ejemplo con fotografías, sabores, precios, porciones e ingredientes.
  3. Configurar `src/app/_layout.tsx` (Stack raíz) y `src/app/(tabs)/_layout.tsx` con las 4 pestañas principales: `Catálogo`, `Buscar`, `Reservas` y `Perfil`.
  4. Crear las pantallas esqueleto de `(tabs)/index.tsx`, `(tabs)/buscar.tsx`, `(tabs)/reservas.tsx`, `(tabs)/perfil.tsx` y `pastel/[id].tsx`.
  5. Crear componentes base (`PastelCard.tsx`, `EmptyState.tsx`) usando `StyleSheet` y Flexbox.
- **Criterios de Aceptación (DoD):**
  - Navegación funcional entre todas las pestañas y apertura de `pastel/[id]` pasando el parámetro `id`.
  - Paleta pastel consistente aplicada en headers, tab bar y tarjetas.

---

### Sprint 2 (Semana 3): Catálogo, Filtros de Búsqueda y Detalles de Porción
- **Alineación:** Propuesta (*Programación de la aplicación — Semana 1 de 2*) | Guía (*Bloque B y Sección 6*).
- **Objetivo:** Cubrir los objetivos específicos 1, 2 y 3 (visualizar catálogo, buscar/filtrar por sabor y precio, consultar ingredientes y porciones disponibles).
- **Tareas:**
  1. **Catálogo (`src/app/(tabs)/index.tsx`):**
     - Renderizar productos con `FlatList`, mostrando foto, nombre, precio por porción y badge de porciones restantes.
     - Agregar acceso rápido a favoritos o indicador de agotado cuando `porcionesDisponibles === 0`.
  2. **Filtros y Búsqueda (`src/app/(tabs)/buscar.tsx`):**
     - `TextInput` para buscar por nombre o ingrediente.
     - Filtros interactivos (`FilterChips.tsx`) por **sabor**, **tipo** y **precio máximo** (ej. hasta \$2.50, \$3.50, todos).
  3. **Detalles de Porción (`src/app/pastel/[id].tsx`):**
     - Recuperar el producto con `useLocalSearchParams<{ id: string }>()`.
     - Mostrar lista clara de ingredientes, descripción, precio y porciones restantes.
     - Controles `+` / `-` para seleccionar cantidad de porciones a apartar (bloqueando valores menores a 1 o mayores al stock).
- **Criterios de Aceptación (DoD):**
  - Búsqueda combinada (texto + sabor + precio) responde en tiempo real sin recargar pantalla.
  - Pantalla de detalle valida correctamente límites de porciones disponibles.

---

### Sprint 3 (Semana 4): Reservas, Favoritos, Perfil/Pedidos y Reto de Mejora
- **Alineación:** Propuesta (*Programación de la aplicación — Semana 2 de 2*) | Guía (*Pasos 5, 8, 9 y Sección 8: Retos de mejora*).
- **Objetivo:** Completar reservas, favoritos, perfil/pedidos (objetivos específicos 4 y 5), persistencia local con `AsyncStorage`, retroalimentación háptica e implementar el reto propio de la guía.
- **Tareas:**
  1. **Persistencia local (`src/lib/storage.ts`):**
     - Guardar y leer JSON en `AsyncStorage` bajo claves con prefijo (`noelysweet:favoritos`, `noelysweet:reservas`, `noelysweet:perfil`).
  2. **Flujo de Reservas (`src/app/(tabs)/reservas.tsx` y acción desde detalle):**
     - Registrar reservas con horario de retiro estimado, calcular subtotal/total y ejecutar `Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success)` al confirmar.
     - Actualizar la disponibilidad de porciones mostrada y permitir cancelar reservas en estado `Pendiente`.
  3. **Perfil, Pedidos y Favoritos (`src/app/(tabs)/perfil.tsx`):**
     - Editar y guardar datos personales del usuario (`nombre`, `telefono`, `correo`).
     - Recargar reservas y favoritos al enfocar la pestaña usando `useFocusEffect` + `useCallback`.
     - Mostrar historial de pedidos con su estado y acceso directo a los pasteles marcados como favoritos.
  4. **Reto de Mejora Propio (elegir 1 para obtener los 2 puntos de rúbrica):**
     - **Alternativa A (Recomendada — integra hardware de la guía):** Pestaña o modal *"Dónde retirar"* con `expo-location` + `react-native-maps` mostrando la ubicación de la pastelería y distancia en km (`distanciaKm`) desde el cliente, con manejo de permiso denegado.
     - **Alternativa B:** Soporte completo de **Modo Oscuro** con `useColorScheme` adaptado a tonos pastel nocturnos.
     - **Alternativa C:** **Metas Dulces / Estadísticas** en Perfil (barra de progreso hacia 10 porciones reservadas y conteo por sabor favorito).
- **Criterios de Aceptación (DoD):**
  - Al cerrar por completo la app y volver a abrirla, favoritos, perfil y reservas permanecen guardados.
  - Si el reto usa permisos (ubicación), existe pantalla/mensaje claro cuando el usuario niega el permiso.

---

### Sprint 4 (Semana 5): Backend Node.js + MySQL y Conexión con la App
- **Alineación:** Propuesta (*Creación y conexión de la base de datos — 1 semana*).
- **Objetivo:** Implementar la base de datos MySQL y la API REST en Node.js definidas en la propuesta, integrándolas en la capa `src/lib/api.ts` sin modificar las pantallas.
- **Tareas:**
  1. Ejecutar `backend/sql/schema.sql` y `seed.sql` en MySQL.
  2. Construir API REST en Node.js (`express`, `mysql2`, `cors`, `dotenv`):
     - `GET /api/pasteles` (soporte de query params `sabor`, `tipo`, `precioMax`, `q`).
     - `GET /api/pasteles/:id`
     - `POST /api/reservas` (transacción SQL que verifica `porciones_disponibles >= cantidad`, inserta reserva/detalle y descuenta stock).
     - `GET /api/clientes/:id/reservas`
     - `PUT /api/clientes/:id`
  3. Implementar `src/lib/api.ts` leyendo `process.env.EXPO_PUBLIC_API_URL`, con timeout y respaldo en `AsyncStorage` si la API no está disponible.
  4. Probar conexión desde el teléfono en la misma red Wi-Fi usando la IP local del equipo (no `localhost` dentro del dispositivo físico).
- **Criterios de Aceptación (DoD):**
  - Una reserva enviada desde la app crea el registro en MySQL y actualiza `porciones_disponibles` de forma atómica.
  - El historial en `perfil.tsx` refleja el estado leído desde la base de datos.

---

### Sprint 5 (Semana 6): Pruebas Integrales, Calidad de Código y Compilación EAS (APK)
- **Alineación:** Propuesta (*Pruebas y arreglos necesarios — 1 semana*) | Guía (*Paso 10, Sección 7 y Errores frecuentes*).
- **Objetivo:** Verificar calidad de código, probar todos los escenarios en dispositivo físico y generar el APK instalable mediante EAS Build.
- **Tareas:**
  1. Ejecutar verificaciones estáticas obligatorias antes de compilar:
     ```bash
     npx expo lint
     npx tsc --noEmit
     npx expo-doctor
     ```
  2. Ejecutar pruebas manuales de extremo a extremo con caché limpia (`npx expo start -c`):
     - Catálogo, filtros combinados, validación de stock en 0, guardado de favoritos, creación/cancelación de reserva, persistencia tras reinicio y flujo de red con backend.
  3. Configurar EAS Build (`npx eas-cli@latest login`, `npx eas-cli@latest build:configure`) y crear `eas.json`:
     ```json
     {
       "build": {
         "preview": {
           "distribution": "internal",
           "android": { "buildType": "apk" }
         },
         "production": {
           "android": { "buildType": "app-bundle" }
         }
       }
     }
     ```
  4. *(Si se eligió el reto de Mapa)*: configurar `android.config.googleMaps.apiKey` en `app.json` antes de generar el APK.
  5. Compilar APK de pruebas: `npx eas-cli@latest build -p android --profile preview`, descargarlo e instalarlo en un teléfono Android real.
  6. Documentar en `bitacora-errores.md` cada problema encontrado (causa y solución).
- **Criterios de Aceptación (DoD):**
  - `npx expo lint` y `npx tsc --noEmit` finalizan con código `0`.
  - APK instalado y verificado en dispositivo Android físico sin depender de Expo Go.

---

### Sprint 6 (Semana 7): Documentación Final, Evidencias y Presentación
- **Alineación:** Propuesta (*Entrega y presentación — 1 semana*) | Guía (*Sección 8: Entregables, Rúbrica y Autoevaluación*).
- **Objetivo:** Consolidar todos los entregables académicos y preparar la demostración técnica.
- **Tareas:**
  1. Actualizar `README.md` con: propósito de NOELY SWEET, arquitectura en 3 capas, requisitos, instrucciones de ejecución (frontend Expo y backend Node/MySQL) y enlace al APK de EAS.
  2. Recopilar capturas de pantalla reales en el celular de todas las pantallas funcionando.
  3. Grabar **video corto (máximo 3 minutos)** demostrando el flujo completo en el celular y explicando decisiones técnicas (Expo Router, separación en 3 capas, MySQL/AsyncStorage y el reto de mejora).
  4. Verificar la lista de autoevaluación de la guía (explicar cada archivo, diferencia `props` vs. `useState`, manejo de permisos y creación de nuevas rutas).
  5. Verificar repositorio limpio en GitHub (sin `node_modules/` ni credenciales `.env` subidas).
- **Criterios de Aceptación (DoD):**
  - Paquete completo de entregables verificado contra la rúbrica de 10 puntos.

---

## 4. Control de Calidad y Matriz de Errores Frecuentes

| Síntoma / Error | Causa Probable | Solución Documentada |
| :--- | :--- | :--- |
| *Project is incompatible with this version of Expo Go* | Versión de Expo Go desactualizada respecto a SDK 58 | Actualizar Expo Go o ejecutar `npx expo install --fix` |
| *Unable to resolve module* | Paquete no instalado con Expo o ruta `@/` mal escrita | Verificar ruta y ejecutar `npx expo install <paquete>` |
| El QR no conecta en Expo Go | Redes Wi-Fi distintas o firewall de Windows | Ejecutar `npx expo start --tunnel` |
| La app móvil no conecta al backend Node.js | Uso de `localhost` en lugar de IP LAN o puerto bloqueado | Usar `http://<IP_LOCAL_PC>:3000` en `EXPO_PUBLIC_API_URL` y abrir puerto en firewall |
| Pantalla en blanco en mapa (APK) | Falta `android.config.googleMaps.apiKey` en `app.json` | Configurar clave de Google Maps SDK for Android y recompilar con EAS |

---

## 5. Rúbrica de Evaluación y Checklist Final (10 puntos)

| Criterio | Puntaje | Sprint | Checklist de Verificación |
| :--- | :---: | :---: | :--- |
| **Investigación** | 2 | Sprint 0 | [ ] `investigacion.md` con 12 respuestas propias y fuentes oficiales |
| **Funcionamiento** | 3 | Sprints 1–5 | [ ] Catálogo, filtros, detalle, reservas, perfil y favoritos sin errores en celular |
| **Mejora propia** | 2 | Sprint 3 | [ ] Al menos 1 reto de la guía implementado e integrado en la UI |
| **Código y orden** | 1 | Sprints 1–6 | [ ] Capas `src/app`, `src/data`, `src/lib` ordenadas, lint/TS limpios y `README.md` |
| **Presentación** | 1 | Sprint 6 | [ ] Video ≤ 3 min explicando app en uso y decisiones técnicas |
| **Bitácora de errores** | 1 | Sprints 0–5 | [ ] `bitacora-errores.md` con análisis causa-solución |
| **Extra (Opcional)** | + | Sprint 5 | [ ] Enlace de descarga del APK generado con `eas build` |

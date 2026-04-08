# Arquitectura de Base de Datos - Centro IA UCA

Este documento detalla el modelo lógico y relacional diseñado para la plataforma de gestión del Centro de IA UCA.

## Modelo Logico (Tablas)

### 1. Usuarios y Roles
- **roles**: `id` (PK), `nombre` (Admin, Editor, Usuario), `descripcion`.
- **usuarios**: `id` (PK), `nombre_usuario`, `email`, `password_hash`, `biografia`, `avatar_url`, `rol_id` (FK -> roles.id), `fecha_registro`.

### 2. Contenido (Posts y Pilar Estratégico)
- **pilares**: `id` (PK), `nombre` (Factor Humano, Laboratorio, Tendencias), `descripcion`, `color_hex`.
- **categorias**: `id` (PK), `nombre`, `slug`, `pilar_id` (FK -> pilares.id).
- **posts**: `id` (PK), `titulo`, `resumen`, `contenido`, `slug`, `imagen_portada`, `estado` (borrador, publicado, archivado), `autor_id` (FK -> usuarios.id), `categoria_id` (FK -> categorias.id), `pilar_id` (FK -> pilares.id), `fecha_creacion`, `fecha_actualizacion`.

### 3. Taxonomía y Engagement
- **etiquetas**: `id` (PK), `nombre`, `slug`.
- **post_etiquetas** (N:N): `post_id` (FK), `etiqueta_id` (FK).
- **comentarios**: `id` (PK), `post_id` (FK), `usuario_id` (FK), `contenido`, `fecha`, `parent_id` (Auto-relación para hilos).
- **favoritos** (N:N): `usuario_id` (FK), `post_id` (FK), `fecha_agregado`.

## Relaciones Detalladas

- **Categorías a Posts (1:N)**: Cada categoría puede agrupar múltiples artículos, pero un artículo pertenece a una categoría principal para mantener la estructura jerárquica.
- **Pilar Estratégico**: Se incluye `pilar_id` en la tabla `posts` para permitir filtrado de alto nivel (Métricas de lectura por pilar) sin necesidad de JOINs complejos en las consultas de analítica.
- **Posts a Etiquetas (N:N)**: Implementada mediante la tabla intermedia `post_etiquetas`. Permite una categorización flexible (ej. un post puede hablar de "Ética" y "RAIP" simultáneamente).
- **Usuarios a Favoritos (N:N)**: Relación que permite a los alumnos e investigadores guardar contenido para lectura posterior.

## Diagrama Entidad-Relación (Mermaid)

```mermaid
erDiagram
    ROLES ||--o{ USUARIOS : asigna
    USUARIOS ||--o{ POSTS : escribe
    USUARIOS ||--o{ COMENTARIOS : comenta
    USUARIOS ||--o{ FAVORITOS : guarda
    POSTS ||--o{ COMENTARIOS : recibe
    POSTS ||--o{ FAVORITOS : es_guardado
    PILARES ||--o{ CATEGORIAS : contiene
    PILARES ||--o{ POSTS : clasifica
    CATEGORIAS ||--o{ POSTS : agrupa
    POSTS }o--o{ ETIQUETAS : tiene
```

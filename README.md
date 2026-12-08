# Estrategi Estudio — sitio comercial

Sitio web estático, responsive y en español para presentar los productos y servicios de Estrategi Estudio.

## Estado
- Primera versión de interfaz creada.
- Navegación adaptable a móvil.
- Catálogo con estados explícitos: en validación, en desarrollo, en planeación y por definir.
- Formulario de contacto únicamente visual; todavía no transmite ni almacena información.
- No incluye cobros, registro de usuarios, agenda, chat ni IA operativa. Esas funciones requieren alcance, backend, políticas de privacidad y configuración antes de habilitarse.

## Archivos
- `index.html`: estructura y contenido.
- `styles.css`: identidad visual y diseño adaptable.
- `script.js`: menú móvil y comportamiento inicial del formulario.

## Despliegue
Proyecto estático sin dependencias de npm. Puede publicarse desde GitHub con Cloudflare Pages conectando este repositorio y seleccionando:
- Framework preset: None
- Build command: dejar vacío
- Build output directory: /

No se requiere base de datos para esta primera versión.

## Pendientes antes de producción
1. Confirmar identidad visual definitiva, logotipo y datos de contacto.
2. Conectar el formulario a un endpoint seguro y probar recepción real.
3. Añadir páginas legales y aviso de privacidad.
4. Revisar textos, precios, condiciones y disponibilidad de cada producto.
5. Probar enlaces, accesibilidad y rendimiento en móvil y escritorio.

## Restricción comercial
No mostrar como disponibles funciones o productos que no hayan pasado pruebas reales. No introducir servicios de pago sin aprobación expresa.

## Publicación
Proyecto vinculado a Cloudflare Pages como `estrategi-estudio.pages.dev`. La publicación automática se verificará tras el primer evento de push posterior a la vinculación.


## Verificación de publicación
- Commit de verificación para comprobar que Cloudflare Pages ejecuta un despliegue desde la rama `main` mediante la integración de GitHub.

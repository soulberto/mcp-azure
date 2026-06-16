# Release Workflow

Este documento deja estandarizado el flujo para implementar nuevas funcionalidades, versionar y publicar sin repetir errores operativos.

## Objetivo

Tener siempre el mismo proceso para:

1. Implementar la funcionalidad
2. Actualizar documentación
3. Validar build y paquete NPM
4. Versionar correctamente
5. Publicar en NPM
6. Committear y replicar en Git

## Flujo recomendado

### 1. Implementación

- Hacer cambios de código en `src/index.ts`
- Actualizar `README.md` si cambian tools, ejemplos o comportamiento
- Agregar PRD o notas de release solo si aportan contexto real del cambio

### 2. Validación previa

Ejecutar:

```bash
npm run release:check
```

Esto valida:

- compilación TypeScript
- empaquetado NPM con `npm pack --dry-run`

## 3. Bump de versión

Usar uno de estos comandos:

```bash
npm run release:version:patch
npm run release:version:minor
npm run release:version:major
```

Esto actualiza:

- `package.json`
- `package-lock.json`

## 4. Publicación en NPM

Ejecutar:

```bash
npm run release:publish
```

Requisitos:

- Estar autenticado en `npm`
- Tener permisos para publicar `@slorenzot/mcp-azure`
- Si NPM exige 2FA, usar una sesión válida o token compatible con publish

## 5. Commit y push

Después de publicar:

```bash
git status
git add package.json package-lock.json README.md src/index.ts
git commit -m "Release version X.Y.Z"
git push origin main
```

Si hubo cambios funcionales más grandes, usar primero un commit de feature y luego un commit separado para el bump de release.

## Reglas prácticas

- No republicar la misma versión
- Siempre verificar la versión publicada antes de volver a publicar:

```bash
npm view @slorenzot/mcp-azure version
```

- No publicar si `README.md` quedó desalineado con las tools reales
- No depender de memoria para el flujo: usar siempre los scripts del proyecto

## Flujo corto recomendado

Para una feature nueva:

```bash
npm run release:check
npm run release:version:patch
npm run release:check
npm run release:publish
git add .
git commit -m "Release version X.Y.Z"
git push origin main
```

## Notas

- El paquete NPM ahora publica solo archivos necesarios:
  - `dist/`
  - `README.md`
  - `LICENSE`
- Esto evita subir PRDs, notas históricas y archivos internos que no son parte del runtime del paquete.

# Reglas mínimas para trabajar limpio con Git/GitHub

> Objetivo: trabajar sin romper `main`, con historial claro y cambios revisables.

---

## 0) Convenciones
- **Rama principal (default):** `main`
- **Una rama por cambio/tarea:** `antonio/feature-x`, `antonio/fix-bug-123`, `docs/intro`
- **Nombres en kebab-case** y descriptivos

---

## 1) Ramas (branching)
- **No trabajes directo en `main`.**
- Flujo: crea rama → commits → **Pull Request (PR)** → revisión → **merge a `main`**.
- Crear rama:
  ```bash
  git checkout -b antonio/feature-x
Subir rama al remoto:

bash
Copiar código
git push -u origin antonio/feature-x

2) Commits
Pequeños y atómicos (un tema por commit).

Mensaje corto en presente con prefijo:

add: nueva funcionalidad

fix: corrección

docs: documentación

chore: tareas menores

Ejemplos:

text
Copiar código
add: flujo de invitaciones en n8n
fix: typo en README
docs: guía de instalación

3) Pull Requests (PR)
Un PR = propuesta para fusionar tu rama en main.

Título claro y descripción breve (qué/por qué/cómo validar).

Si aplica, enlaza issues: Closes #123.

Preferir Squash merge (un commit limpio en main).

4) Protege main (barandas)
En el repo: Settings → Branches → Add branch protection rule

Branch pattern: main

✅ Require a pull request before merging

✅ Require linear history (historial sin “bolas” de merge)

(Opc.) Require approvals = 1 cuando empieces a colaborar

Resultado: nadie (ni tú) empuja directo a main; todo entra por PR.

5) Ignorar basura (.gitignore)
Crea un .gitignore acorde a tu stack (macOS/Node/Python, etc.).

Úsalo desde el inicio para evitar subir .DS_Store, builds, credenciales, etc.

Ejemplo mínimo (macOS + Node):

gitignore
Copiar código
# macOS
.DS_Store

# Node
node_modules/
dist/
.env

6) Seguridad básica
2FA activado (TOTP con 1Password) y recovery codes guardados.

Nunca subas secretos (tokens, claves). Usa variables/Secrets del repo.

SSH ED25519 con passphrase (una clave por dispositivo).

7) Salud del repo
README.md que permita correr el proyecto en 5 minutos.

LICENSE si el repo es público (MIT es una opción simple).

Dependabot alerts activadas (avisos y PRs de seguridad).

Archiva lo que ya no uses (mejor que borrar si puedes necesitarlo).

8) Flujo diario (chuleta)
bash
Copiar código
# Entrar al repo
git pull --ff-only

# Crear/entrar a tu rama de trabajo
git checkout -b antonio/feature-x   # (solo la 1ª vez)
# ...haz cambios...

# Guardar
git add .
git commit -m "add: X"

# Enviar al remoto (1ª vez en la rama)
git push -u origin antonio/feature-x

# Abrir PR en GitHub → revisión → merge (squash) → borrar rama

9) Rescates rápidos
bash
Copiar código
git status                # ¿qué cambió?
git restore <archivo>     # descartar cambios locales en un archivo
git log --oneline --graph # ver historial compacto
git revert <hash>         # revertir un commit sin reescribir historia

10) Dónde guardar este documento
En la raíz del repo, o

En docs/REGLAS-LIMPIEZA.md (la carpeta se crea sola al escribir la ruta).

markdown
Copiar código

¿Dónde se guarda y cómo?  
— En GitHub Web: **Add file → Create new file**, nombra `REGLAS-LIMPIEZA.md` (o `docs/REGLAS-LIMPIEZA.md`), pega, y pulsa **Commit changes… → Commit changes**. Las subcarpetas se crean escribiendo `/` en el nombre. :contentReference[oaicite:0]{index=0}

**Notas de referencia (por si quieres validar las prácticas):** crear archivos desde la web, cambiar la default branch, reglas de ramas protegidas (incl. *Require linear history*), activar Dependabot, usar `.gitignore` y plantillas, y el flujo de Pull Requests. :contentReference[oaicite:1]{index=1}

Si quieres, ahora te paso en otro bloque el `PLAN-EXPRES.md` para que lo subas también y dejamos ambos listos.
::contentReference[oaicite:2]{index=2}

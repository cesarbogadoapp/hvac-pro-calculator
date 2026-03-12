# 🚀 GUÍA COMPLETA: GitHub + Netlify + VS Code

Esta guía te lleva paso a paso desde cero hasta tener tu app desplegada en Netlify con sincronización automática desde GitHub.

---

## 📋 PARTE 1: PREPARAR VS CODE

### 1. Descargar los Archivos

Descarga estos archivos en una carpeta llamada `hvac-pro-calculator`:

```
hvac-pro-calculator/
├── hvac-calculator.html
├── manifest.json
├── service-worker.js
├── netlify.toml
├── .gitignore
├── LICENSE.txt
└── README-GITHUB.md (renombrar a README.md)
```

### 2. Abrir en VS Code

1. Abre **Visual Studio Code**
2. **File → Open Folder**
3. Selecciona la carpeta `hvac-pro-calculator`
4. Aparecerá tu proyecto en el explorador lateral

### 3. Instalar Extensión Live Server (Opcional pero recomendado)

1. Click en el ícono de **Extensiones** (cuadrado con 4 cuadritos)
2. Busca: `Live Server`
3. Click **Install** en la extensión de Ritwick Dey
4. Listo

### 4. Probar Localmente

**Opción A: Con Live Server (Recomendado)**
1. Click derecho en `hvac-calculator.html`
2. Selecciona **"Open with Live Server"**
3. Se abre automáticamente en tu navegador: `http://127.0.0.1:5500/hvac-calculator.html`

**Opción B: Con Terminal integrado**
1. **Terminal → New Terminal** (o Ctrl + `)
2. Ejecuta:
   ```bash
   python -m http.server 8000
   ```
3. Abre navegador: `http://localhost:8000/hvac-calculator.html`

**✅ VERIFICA:** La app debe funcionar perfectamente, sin errores en consola.

---

## 📋 PARTE 2: CREAR REPOSITORIO EN GITHUB

### 1. Ir a GitHub

1. Abre tu navegador y ve a: **https://github.com**
2. Inicia sesión con tu cuenta
3. Si no tienes cuenta, crea una (es gratis)

### 2. Crear Nuevo Repositorio

1. Click en el botón **"+"** arriba a la derecha
2. Selecciona **"New repository"**

3. **Configuración del repositorio:**
   ```
   Repository name: hvac-pro-calculator
   Description: Calculadora profesional HVAC - Diagnóstico SH/SC
   
   Visibilidad:
   ○ Public (recomendado - gratis para Netlify)
   ○ Private (si prefieres privacidad)
   
   ☑ Add a README file → NO marcar (ya tenemos uno)
   ☐ Add .gitignore → NO marcar (ya tenemos uno)
   ☐ Choose a license → NO marcar (ya tenemos uno)
   ```

4. Click **"Create repository"**

### 3. Copiar URL del Repositorio

Verás una pantalla con instrucciones. Copia la URL, algo como:
```
https://github.com/tu-usuario/hvac-pro-calculator.git
```

---

## 📋 PARTE 3: CONECTAR VS CODE CON GITHUB

### 1. Abrir Terminal en VS Code

**Terminal → New Terminal** (o Ctrl + `)

### 2. Configurar Git (Solo primera vez)

```bash
# Configurar tu nombre
git config --global user.name "Tu Nombre"

# Configurar tu email (el mismo de GitHub)
git config --global user.email "tu-email@ejemplo.com"
```

### 3. Inicializar Repositorio Local

```bash
# Inicializar Git en la carpeta
git init

# Ver archivos sin seguimiento
git status
```

### 4. Agregar Archivos al Staging

```bash
# Agregar todos los archivos
git add .

# Ver qué se agregó
git status
```

### 5. Hacer el Primer Commit

```bash
git commit -m "Initial commit: HVAC Pro Calculator v1.0"
```

### 6. Conectar con GitHub

```bash
# Agregar repositorio remoto (usa TU URL de GitHub)
git remote add origin https://github.com/tu-usuario/hvac-pro-calculator.git

# Verificar que se agregó
git remote -v
```

### 7. Cambiar a Rama Main (si es necesario)

```bash
# Renombrar rama master a main (GitHub usa main ahora)
git branch -M main
```

### 8. Push Inicial a GitHub

```bash
# Subir archivos a GitHub
git push -u origin main
```

**Si te pide autenticación:**
- **Username:** tu-usuario-de-github
- **Password:** usa un **Personal Access Token** (no tu contraseña)

#### Crear Personal Access Token:
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token → Marcar: `repo`
3. Copiar el token (solo se muestra una vez)
4. Usar como password en VS Code

**✅ VERIFICA:** Recarga tu repositorio en GitHub, deben aparecer todos los archivos.

---

## 📋 PARTE 4: CONECTAR NETLIFY

### 1. Ir a Netlify

1. Abre: **https://www.netlify.com**
2. Click **"Sign up"** (o Log in si ya tienes cuenta)
3. **Recomendado:** Sign up con GitHub (más fácil)

### 2. Importar desde GitHub

1. En el Dashboard de Netlify, click **"Add new site"**
2. Selecciona **"Import an existing project"**
3. Click **"Deploy with GitHub"**

4. **Autorizar Netlify:**
   - Te redirige a GitHub
   - Click **"Authorize Netlify"**
   - Selecciona los repositorios a los que Netlify puede acceder
   - Recomendado: Solo repositorios seleccionados

5. **Seleccionar repositorio:**
   - Busca: `hvac-pro-calculator`
   - Click en él

### 3. Configurar Deploy

```
Branch to deploy: main

Build settings:
Base directory: (dejar vacío)
Build command: (dejar vacío)
Publish directory: . (un punto)
```

### 4. Deploy!

1. Click **"Deploy site"**
2. Netlify empieza a construir tu sitio
3. Espera 1-2 minutos
4. ¡Listo! Tu app está en vivo

### 5. Obtener URL

Netlify te asigna una URL aleatoria tipo:
```
https://random-name-123456.netlify.app
```

**Personalizar el nombre (Opcional):**
1. Site settings → Site details
2. Click **"Change site name"**
3. Nuevo nombre: `hvac-pro-cesar` (debe ser único)
4. Save
5. Nueva URL: `https://hvac-pro-cesar.netlify.app`

---

## 📋 PARTE 5: FLUJO DE TRABAJO (Editar y Actualizar)

### Cada vez que hagas cambios:

1. **Editar archivos** en VS Code

2. **Probar localmente:**
   - Click derecho → Open with Live Server
   - O: `python -m http.server 8000`

3. **Guardar cambios en Git:**
   ```bash
   # Ver archivos modificados
   git status
   
   # Agregar cambios
   git add .
   
   # Hacer commit con descripción
   git commit -m "Descripción de lo que cambiaste"
   
   # Subir a GitHub
   git push
   ```

4. **Netlify despliega automáticamente:**
   - En 1-2 minutos
   - Chequea: Site → Deploys
   - Cuando dice "Published", está listo

**✅ ¡Eso es todo! Cada push a GitHub actualiza Netlify automáticamente.**

---

## 📋 COMANDOS GIT ÚTILES

```bash
# Ver estado actual
git status

# Ver historial de commits
git log --oneline

# Ver diferencias antes de commit
git diff

# Deshacer cambios no guardados
git checkout -- nombre-archivo.html

# Ver ramas
git branch

# Crear rama nueva
git checkout -b nueva-funcion

# Cambiar de rama
git checkout main

# Merge de rama
git merge nueva-funcion

# Actualizar desde GitHub
git pull
```

---

## 📋 SOLUCIÓN DE PROBLEMAS

### Error: "Permission denied (publickey)"

**Solución:** Usa HTTPS en lugar de SSH

```bash
# Ver URL actual
git remote -v

# Si muestra git@github.com, cambia a HTTPS:
git remote set-url origin https://github.com/tu-usuario/hvac-pro-calculator.git
```

### Error: "Authentication failed"

**Solución:** Usa Personal Access Token

1. GitHub → Settings → Developer settings → Personal access tokens
2. Generate new token → Marcar `repo`
3. Copiar token
4. Usar como password en git push

### Netlify no despliega cambios

1. Chequea Deploys en Netlify
2. Si hay error, lee el log
3. Verifica que los archivos estén en GitHub
4. Manual deploy: Deploys → Trigger deploy → Deploy site

### Live Server no funciona

1. Verifica que instalaste la extensión
2. Click derecho en HTML → debe aparecer "Open with Live Server"
3. Alternativa: usa `python -m http.server 8000`

---

## 📋 CHECKLIST FINAL

### ✅ VS Code Setup
- [ ] Proyecto abierto en VS Code
- [ ] Extensión Live Server instalada (opcional)
- [ ] App funciona localmente sin errores

### ✅ GitHub
- [ ] Repositorio creado en GitHub
- [ ] Git configurado con tu nombre y email
- [ ] Archivos subidos a GitHub
- [ ] README visible en repositorio

### ✅ Netlify
- [ ] Cuenta creada en Netlify
- [ ] Repositorio conectado
- [ ] Primer deploy exitoso
- [ ] URL funcionando
- [ ] Deploy automático probado (hacer un cambio y push)

---

## 🎉 ¡FELICITACIONES!

Ahora tienes un workflow profesional:

```
VS Code (Edición)
    ↓
Git (Control de versiones)
    ↓
GitHub (Repositorio remoto)
    ↓
Netlify (Deploy automático)
    ↓
Tu app en vivo! 🚀
```

**Cada cambio que hagas se despliega automáticamente en minutos.**

---

## 📞 Recursos Útiles

- **Git Cheatsheet:** https://education.github.com/git-cheat-sheet-education.pdf
- **Netlify Docs:** https://docs.netlify.com
- **VS Code Docs:** https://code.visualstudio.com/docs

---

**¡Éxito con tu proyecto HVAC Pro Calculator!** 🛠️✨

César Bogado © 2025

# ⚡ RESUMEN RÁPIDO - GitHub + Netlify

## 📥 PASO 1: DESCARGAR ARCHIVOS

Descarga estos 9 archivos en una carpeta llamada `hvac-pro-calculator`:

### ✅ Archivos Principales (OBLIGATORIOS):
1. ✅ `hvac-calculator.html` - Aplicación principal
2. ✅ `manifest.json` - Configuración PWA
3. ✅ `service-worker.js` - Funcionalidad offline
4. ✅ `index.html` - Página de inicio (redirección)

### ✅ Archivos de Configuración:
5. ✅ `netlify.toml` - Configuración de Netlify
6. ✅ `.gitignore` - Archivos ignorados por Git

### ✅ Documentación:
7. ✅ `README-GITHUB.md` - **RENOMBRAR a `README.md`**
8. ✅ `LICENSE.txt` - Licencia del proyecto
9. ✅ `GUIA-GITHUB-NETLIFY.md` - Guía completa (referencia)

---

## 💻 PASO 2: ABRIR EN VS CODE

```bash
# 1. Abrir VS Code
code .

# 2. File → Open Folder → Seleccionar "hvac-pro-calculator"
```

### Instalar Extensión Live Server (Opcional):
1. Extensions (Ctrl+Shift+X)
2. Buscar: "Live Server"
3. Install (Ritwick Dey)

---

## 🧪 PASO 3: PROBAR LOCALMENTE

### Opción A: Live Server (Recomendado)
```
Click derecho en index.html → Open with Live Server
```

### Opción B: Terminal
```bash
# Abrir terminal en VS Code (Ctrl + `)
python -m http.server 8000

# Abrir: http://localhost:8000
```

**✅ VERIFICAR:** La app debe funcionar sin errores.

---

## 🌐 PASO 4: CREAR REPOSITORIO EN GITHUB

1. **Ir a:** https://github.com
2. **Click:** botón "+" → New repository
3. **Configurar:**
   ```
   Repository name: hvac-pro-calculator
   Description: Calculadora profesional HVAC
   Public ✓
   
   NO marcar:
   □ Add README
   □ Add .gitignore
   □ Add license
   ```
4. **Click:** Create repository
5. **Copiar URL:** `https://github.com/TU-USUARIO/hvac-pro-calculator.git`

---

## 🔗 PASO 5: CONECTAR GIT

Abre terminal en VS Code y ejecuta:

```bash
# Configurar Git (solo primera vez)
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email@gmail.com"

# Inicializar repositorio
git init

# Agregar archivos
git add .

# Primer commit
git commit -m "Initial commit: HVAC Pro Calculator v1.0"

# Conectar con GitHub (USA TU URL)
git remote add origin https://github.com/TU-USUARIO/hvac-pro-calculator.git

# Cambiar a rama main
git branch -M main

# Subir a GitHub
git push -u origin main
```

**Si pide password:** Usa Personal Access Token (no tu contraseña de GitHub)

### Crear Token:
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token
3. Marcar: `repo`
4. Copiar token (solo se muestra una vez)
5. Usar como password

**✅ VERIFICAR:** Recarga GitHub, deben aparecer todos los archivos.

---

## 🚀 PASO 6: DESPLEGAR EN NETLIFY

1. **Ir a:** https://www.netlify.com
2. **Sign up con GitHub** (más fácil)
3. **Dashboard → Add new site → Import from Git**
4. **Conectar GitHub:**
   - Deploy with GitHub
   - Authorize Netlify
   - Seleccionar repositorio: `hvac-pro-calculator`
5. **Configurar deploy:**
   ```
   Branch: main
   Base directory: (vacío)
   Build command: (vacío)
   Publish directory: .
   ```
6. **Deploy site**
7. **Esperar 1-2 minutos**
8. **¡Listo!** URL: `https://random-name.netlify.app`

### Personalizar URL (Opcional):
- Site settings → Change site name
- Nuevo nombre: `hvac-pro-TU-NOMBRE`
- URL: `https://hvac-pro-TU-NOMBRE.netlify.app`

---

## 🔄 PASO 7: FLUJO DE TRABAJO

### Cada vez que hagas cambios:

```bash
# 1. Editar archivos en VS Code

# 2. Probar localmente (Live Server)

# 3. Guardar en Git
git add .
git commit -m "Descripción del cambio"
git push

# 4. Netlify despliega automáticamente (1-2 min)
```

**¡Eso es todo!** 🎉

---

## 📋 COMANDOS GIT ESENCIALES

```bash
# Ver estado
git status

# Ver cambios
git diff

# Historial
git log --oneline

# Actualizar desde GitHub
git pull

# Deshacer cambios no guardados
git checkout -- archivo.html
```

---

## 🎯 ESTRUCTURA FINAL

```
hvac-pro-calculator/
├── hvac-calculator.html    ← App principal
├── index.html              ← Redirección automática
├── manifest.json           ← PWA config
├── service-worker.js       ← Offline
├── netlify.toml           ← Config Netlify
├── .gitignore             ← Git ignore
├── README.md              ← Info del proyecto
└── LICENSE.txt            ← Licencia
```

---

## ✅ CHECKLIST FINAL

### VS Code:
- [ ] Proyecto abierto
- [ ] Live Server instalado
- [ ] App funciona localmente

### GitHub:
- [ ] Repositorio creado
- [ ] Archivos subidos
- [ ] README visible

### Netlify:
- [ ] Sitio desplegado
- [ ] URL funcionando
- [ ] Deploy automático activo

---

## 🆘 PROBLEMAS COMUNES

### "Permission denied"
→ Usa HTTPS, no SSH:
```bash
git remote set-url origin https://github.com/TU-USUARIO/hvac-pro-calculator.git
```

### "Authentication failed"
→ Usa Personal Access Token como password

### Netlify no actualiza
→ Chequea Deploys en Netlify
→ Verifica que hiciste `git push`

---

## 🎉 ¡ÉXITO!

Ahora tienes:
- ✅ App funcionando en Netlify
- ✅ Código en GitHub
- ✅ Deploy automático configurado
- ✅ Workflow profesional

**URL de tu app:** `https://tu-sitio.netlify.app`

**Desarrollado por César Bogado © 2025**

---

**Para más detalles, lee:** `GUIA-GITHUB-NETLIFY.md`

# 🛠️ HVAC Pro Calculator

[![Netlify Status](https://api.netlify.com/api/v1/badges/YOUR-BADGE-ID/deploy-status)](https://app.netlify.com/sites/YOUR-SITE-NAME/deploys)

**Calculadora profesional de diagnóstico de sistemas de refrigeración y aire acondicionado.**

Calcula Sobrecalentamiento (SH) y Subenfriamiento (SC) con diagnósticos técnicos automáticos para 7 refrigerantes diferentes.

🌐 **Demo en vivo:** [https://tu-app.netlify.app](https://tu-app.netlify.app)

---

## ✨ Características

### 📊 Refrigerantes Soportados
- **R22** - Sistemas Legacy (SC: -1 a 5°C)
- **R410A** - Residencial estándar (SC: 5 a 10°C)
- **R32** - Alta eficiencia ⚠️ Inflamable (SC: 5 a 10°C)
- **R404A** - Comercial (SC: 0 a 5°C)
- **R134a** - Automotriz (SC: 0 a 5°C)
- **R290** - Propano doméstico ⚠️ Inflamable (SC: 0 a 5°C)
- **R600a** - Isobutano ⚠️ Inflamable (SC: 0 a 3°C)

### 🎯 Funcionalidades Principales

✅ **Tablas PT específicas** por refrigerante con interpolación lineal  
✅ **Rangos técnicos correctos** para cada gas  
✅ **3 niveles de severidad:** Normal / Advertencia / Crítico  
✅ **Modo sin presión de alta:** Cálculo estimado con temperatura ambiente  
✅ **Diagnósticos técnicos:** Causas probables y recomendaciones  
✅ **Advertencias de seguridad:** Para gases inflamables  
✅ **Historial de mediciones:** Últimas 5 lecturas guardadas  
✅ **Exportación a PDF:** Reportes profesionales  
✅ **Gráficos comparativos:** Visualización de valores  
✅ **PWA instalable:** Funciona offline en móvil y desktop  
✅ **100% responsive:** Diseño adaptado a todos los dispositivos  

---

## 🚀 Instalación y Uso

### Opción 1: Usar desde la web (Más fácil)

Simplemente accede a: **[https://tu-app.netlify.app](https://tu-app.netlify.app)**

La app funciona completamente en el navegador, sin necesidad de instalar nada.

### Opción 2: Instalar como PWA

#### En Android (Chrome):
1. Abre la app en Chrome
2. Toca "Agregar a pantalla de inicio" en el banner
3. La app se instala y funciona offline

#### En iOS (Safari):
1. Abre la app en Safari
2. Toca el botón Compartir 📤
3. Selecciona "Agregar a pantalla de inicio"

#### En Desktop (Chrome/Edge):
1. Abre la app en Chrome o Edge
2. Click en el ícono ⊕ en la barra de direcciones
3. Click en "Instalar HVAC Pro"

### Opción 3: Desarrollo local

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/hvac-pro-calculator.git
cd hvac-pro-calculator

# Abrir con VS Code
code .

# Iniciar servidor local con Python
python -m http.server 8000

# O con Node.js
npx http-server -p 8000

# Abrir en navegador
http://localhost:8000/hvac-calculator.html
```

---

## 📖 Cómo Usar la Calculadora

### Cálculo Normal (con presión de alta):

1. **Seleccionar refrigerante** (R22, R410A, R32, etc.)
2. **Ingresar presiones:**
   - Presión Baja (PSI) - del manómetro azul
   - Presión Alta (PSI) - del manómetro rojo
3. **Ingresar temperaturas:**
   - Temperatura del caño de succión (°C)
   - Temperatura del caño de líquido (°C)
4. **Click "CALCULAR DIAGNÓSTICO"**
5. **Ver resultados:**
   - Temperaturas de saturación
   - SH y SC calculados
   - Diagnóstico técnico con semáforo

### Modo Estimado (sin presión de alta):

Para equipos split sin puerto de alta:

1. **Dejar vacío** el campo "Presión Alta"
2. **Ingresar** Temperatura Ambiente Exterior (°C)
3. La app calculará: `Temp. Condensación = Ambiente + 15°C`
4. El diagnóstico mostrará una nota indicando que es estimado

---

## 🔧 Desarrollo

### Estructura del Proyecto

```
hvac-pro-calculator/
├── hvac-calculator.html    # Aplicación principal
├── manifest.json           # Configuración PWA
├── service-worker.js       # Caché offline
├── netlify.toml           # Configuración Netlify
├── .gitignore             # Archivos ignorados por Git
├── LICENSE.txt            # Licencia MIT
└── README.md              # Este archivo
```

### Tecnologías Utilizadas

- **HTML5** - Estructura
- **CSS3** - Estilos y animaciones
- **JavaScript (Vanilla)** - Lógica y cálculos
- **Chart.js** - Gráficos comparativos
- **jsPDF** - Exportación a PDF
- **Service Worker** - Funcionalidad offline

### Modificar y Actualizar

1. **Editar archivos** en VS Code
2. **Probar localmente:**
   ```bash
   python -m http.server 8000
   ```
3. **Commit y push:**
   ```bash
   git add .
   git commit -m "Descripción de cambios"
   git push origin main
   ```
4. **Netlify despliega automáticamente** en 1-2 minutos

---

## 📊 Tabla de Rangos por Refrigerante

| Refrigerante | SH Normal (°C) | SC Normal (°C) | Tipo de Sistema |
|--------------|----------------|----------------|-----------------|
| R22          | 8 - 12         | -1 a 5         | Expansión       |
| R410A        | 8 - 12         | 5 - 10         | Expansión       |
| R32          | 8 - 12         | 5 - 10         | Expansión       |
| R404A        | 8 - 12         | 0 - 5          | Expansión       |
| R134a        | 8 - 12         | 0 - 5          | Expansión       |
| R290         | 4 - 8          | 0 - 5          | Capilar         |
| R600a        | 2 - 6          | 0 - 3          | Capilar         |

---

## 🎨 Capturas de Pantalla

*Próximamente: Agregar screenshots de la app*

---

## 🤝 Contribuir

Las contribuciones son bienvenidas! Para cambios importantes:

1. Fork el proyecto
2. Crea una rama: `git checkout -b feature/nueva-funcion`
3. Commit tus cambios: `git commit -m 'Agregar nueva función'`
4. Push a la rama: `git push origin feature/nueva-funcion`
5. Abre un Pull Request

---

## 📝 Roadmap

- [ ] Agregar más refrigerantes (R452B, R454B)
- [ ] Modo oscuro/claro
- [ ] Soporte multiidioma (inglés, portugués)
- [ ] Calculadora de carga por peso
- [ ] Base de datos de equipos
- [ ] Comparación de lecturas anteriores
- [ ] Exportar a Excel

---

## 🐛 Reportar Problemas

Si encuentras un bug o tienes una sugerencia:

1. Ve a [Issues](https://github.com/tu-usuario/hvac-pro-calculator/issues)
2. Click en "New Issue"
3. Describe el problema o sugerencia

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT con restricciones comerciales.

**Desarrollado por César Bogado © 2025**

Ver [LICENSE.txt](LICENSE.txt) para más detalles.

---

## 🙏 Agradecimientos

- Chart.js por los gráficos
- jsPDF por la exportación a PDF
- Comunidad HVAC/R por el feedback técnico

---

## 📞 Contacto

**Desarrollador:** César Bogado  
**Versión:** 1.0.0  
**Última actualización:** Enero 2025

---

⭐ Si te resulta útil esta herramienta, ¡dale una estrella al repositorio!

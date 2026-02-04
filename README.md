# 🎰 Loto Más PRO - Analizador Estadístico

Analizador estadístico avanzado para el Loto Más de Leidsa (República Dominicana) con predicciones fijas diarias basadas en algoritmos estilo lotería real.

![Loto Más PRO](https://img.shields.io/badge/Loto%20M%C3%A1s-PRO-gold?style=for-the-badge)
![PWA Ready](https://img.shields.io/badge/PWA-Ready-blue?style=for-the-badge)
![Offline](https://img.shields.io/badge/Offline-Capable-green?style=for-the-badge)

## 📱 Demo en Vivo

👉 **[Abrir Aplicación](https://TU-USUARIO.github.io/loto-mas-pro/)**

## ✨ Características

### 🔒 Predicción Fija del Día
- Genera predicciones que **NO cambian** durante el día
- Usa la fecha como semilla para resultados consistentes
- Predicciones separadas para Miércoles y Sábado

### 🧮 Algoritmo Avanzado
| Factor | Peso | Descripción |
|--------|------|-------------|
| Frecuencia por día | 25% | Patrones específicos de Miércoles/Sábado |
| Frecuencia general | 20% | Histórico completo |
| Números debidos | 25% | Números que no salen hace tiempo |
| Balance par/impar | Auto | Mantiene proporción 3-3 o 4-2 |
| Balance alto/bajo | Auto | Distribuye entre 1-20 y 21-40 |
| Suma total | Auto | Apunta al promedio histórico (~120) |

### 🔥 Análisis por Día
- **Miércoles**: Top 10 números calientes específicos
- **Sábado**: Top 10 números calientes específicos
- Patrones y tendencias separadas por día

### ⏰ Números Debidos
- Detecta números que llevan más tiempo sin salir
- Prioriza estadísticamente los más "atrasados"

### 📊 Estadísticas Completas
- Mapa de calor (1-40)
- Frecuencias del "Más" (1-12)
- Frecuencias del "Super" (1-15)
- Suma promedio, pares/impares, altos/bajos

### 💾 Gestión de Datos
- Guardado automático en localStorage
- Exportar/Importar JSON
- Entrada rápida (pegar texto)
- Historial completo editable

## 🚀 Instalación

### Opción 1: GitHub Pages (Recomendado)

1. Haz Fork de este repositorio
2. Ve a **Settings** → **Pages**
3. En "Source" selecciona **main** y **/ (root)**
4. Espera 1-2 minutos
5. Tu app estará en: `https://TU-USUARIO.github.io/loto-mas-pro/`

### Opción 2: Instalación Local

```bash
git clone https://github.com/TU-USUARIO/loto-mas-pro.git
cd loto-mas-pro
# Abre index.html en tu navegador
```

### Opción 3: Servidor Local

```bash
# Con Python
python -m http.server 8000

# Con Node.js
npx serve .

# Con PHP
php -S localhost:8000
```

## 📲 Instalar como App (PWA)

### En Android (Chrome)
1. Abre la página en Chrome
2. Toca el menú ⋮ → **"Instalar app"** o **"Añadir a pantalla de inicio"**
3. Confirma la instalación

### En iPhone (Safari)
1. Abre la página en Safari
2. Toca el botón Compartir 📤
3. Selecciona **"Añadir a pantalla de inicio"**
4. Toca **"Añadir"**

### En Desktop (Chrome/Edge)
1. Abre la página
2. Haz clic en el icono de instalación en la barra de direcciones
3. O menú → **"Instalar Loto Más PRO"**

## 📁 Estructura del Proyecto

```
loto-mas-pro/
├── index.html          # Aplicación principal
├── manifest.json       # Configuración PWA
├── sw.js              # Service Worker (offline)
├── README.md          # Documentación
├── LICENSE            # Licencia MIT
└── icons/
    ├── icon-192.png   # Icono 192x192
    ├── icon-512.png   # Icono 512x512
    └── icon.svg       # Icono vectorial
```

## 🎯 Cómo Usar

### Flujo Semanal Recomendado

1. **Lunes/Martes**: Revisa la predicción fija para el Miércoles
2. **Miércoles 8:55 PM**: Sale el sorteo
3. **Después del sorteo**: Agrega el resultado en "➕ Datos"
4. **Jueves/Viernes**: Revisa la predicción fija para el Sábado
5. **Sábado 8:55 PM**: Sale el sorteo
6. **Repite cada semana**

### Agregar Resultados

**Método 1 - Manual:**
1. Ve a la pestaña "➕ Datos"
2. Ingresa fecha y números
3. Clic en "Guardar Sorteo"

**Método 2 - Entrada Rápida:**
1. Copia el resultado de cualquier página
2. Pégalo en "Entrada Rápida"
3. Clic en "Procesar Texto"
4. Verifica y guarda

## ⚠️ Disclaimer

> **IMPORTANTE**: La lotería es un juego de azar puro. Este analizador es solo para entretenimiento y análisis estadístico. **No garantiza resultados** y no debe usarse como consejo de inversión. Juega responsablemente.

## 🛠️ Tecnologías

- HTML5 + CSS3 + JavaScript (Vanilla)
- Progressive Web App (PWA)
- Service Worker para offline
- LocalStorage para persistencia
- Sin dependencias externas

## 📄 Licencia

MIT License - Libre para uso personal y comercial.

## 🤝 Contribuir

1. Fork el repositorio
2. Crea una rama (`git checkout -b feature/nueva-funcion`)
3. Commit tus cambios (`git commit -m 'Agrega nueva función'`)
4. Push a la rama (`git push origin feature/nueva-funcion`)
5. Abre un Pull Request

## 📞 Soporte

- 🐛 [Reportar Bug](https://github.com/TU-USUARIO/loto-mas-pro/issues)
- 💡 [Sugerir Función](https://github.com/TU-USUARIO/loto-mas-pro/issues)

---

Hecho con ❤️ para la comunidad dominicana 🇩🇴

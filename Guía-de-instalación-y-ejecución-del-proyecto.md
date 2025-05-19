# 📌 Índice de la guía

1. [🔧 Instalación de software requerido](#1.-🔧-instalación-de-software-requerido)
2. [🚀 Configurar y ejecutar el backend](#2.-🚀-configurar-y-ejecutar-el-backend)
3. [🌐 Configurar y ejecutar el frontend](#3.-🌐-configurar-y-ejecutar-el-frontend)

---

## 1. 🔧 Instalación de software requerido


### ✅ 1.1 Instalar Visual Studio Code (opcional pero recomendado)

1. Ir a [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. Descargar el instalador para Windows y ejecutarlo.
3. **Recomendación:** instalá las extensiones sugeridas:

   * Prisma
   * Error Lens
   * Tailwind CSS IntelliSense
   * GitHub Copilot (opcional)

---

### ✅ 1.2 Instalar Git

1. Ingresá a [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Descargá el instalador para Windows.
3. Ejecutá el archivo `.exe` y seguí los pasos por defecto (dejá las opciones como están).

![Screenshot 2025-05-19 185858](https://github.com/user-attachments/assets/9d704306-2580-438b-87b1-b16a68f49032)
![Screenshot 2025-05-19 190009](https://github.com/user-attachments/assets/f52aceac-e962-4de4-b243-907935ccf4de)

---

### ✅ 1.3 Instalar Node.js (incluye npm)

1. Ir a [https://nodejs.org](https://nodejs.org)
2. Descargar la **versión LTS (recomendada)** para Windows.
3. Ejecutar el instalador y aceptar los valores por defecto.

> Verificá la instalación abriendo una terminal (CMD o PowerShell):

```bash
node -v
npm -v
```

![install-node](https://github.com/user-attachments/assets/a4c04330-6c21-401b-9e00-14308f06f0a1)

---

### ✅ 1.4 Clonar el repositorio

1. Abrí la terminal o Git Bash.
2. Ejecutá:

```bash
git clone https://github.com/MVRU/Conectando-Corazones.git
cd Conectando-Corazones
```

![arbol-de-carpetas](https://github.com/user-attachments/assets/e916b2e6-a093-4fbd-872c-b987c03cb21d)

---

## 2. 🚀 Configurar y ejecutar el backend

> 📁 Navegá a la carpeta `/backend` dentro del proyecto clonado.

```bash
cd backend
```

### ✅ 2.1 Instalar dependencias

```bash
npm install
```

![Screenshot 2025-05-19 190424](https://github.com/user-attachments/assets/8478b35d-bdce-454b-863a-0a89386b2ef8)
> Desde la terminal de Visual Studio Code con Git Bash.

---

### ✅ 2.2 Crear y configurar el archivo `.env`

1. Copiá el archivo de ejemplo:

```bash
cp .env.example .env
```

2. Completá los valores requeridos (si no los tenés, consultá al equipo).

![Ejemplo de archivo .env](https://github.com/user-attachments/assets/ce16693b-cf3e-4ce5-b1ea-0f4a944308e8)

> ⚠️ Las variables de entorno contienen datos sensibles que no deben compartise públicamente.

---

### ✅ 2.3 Ejecutar el backend en modo desarrollo

```bash
npm run dev
```

✔️ El servidor se inicia en `http://localhost:3000`

---

## 3. 🌐 Configurar y ejecutar el frontend

> 📁 Navegá a la carpeta `/frontend` dentro del proyecto.

```bash
cd ../frontend
```

### ✅ 3.1 Instalar dependencias

```bash
npm install
```

---

### ✅ 3.2 Crear archivo `.env` para frontend (si aplica)

1. Copiá `.env.example` si está disponible:

```bash
cp .env.example .env
```

2. Configurá la URL del backend (por ejemplo):

```env
VITE_API_URL=http://localhost:3000
```

---

### ✅ 3.3 Ejecutar el frontend

```bash
npm run dev
```

✔️ La aplicación se iniciará en `http://localhost:5173`
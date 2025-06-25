
# 1. Manual Técnico - Instalación del Gestor de Competiciones (Windows - Sin ORM)

## 1.1 Requisitos Previos

Asegúrate de tener instalados los siguientes programas:

- [Node.js 18.x o superior](https://nodejs.org)
- [MySQL Server 8.0+](https://dev.mysql.com/downloads/installer/)
- [Git](https://git-scm.com/download/win)
- [Visual Studio Code (opcional)](https://code.visualstudio.com)
- [Postman (opcional)](https://www.postman.com/downloads/)

---

## 1.2 Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/gestor-competencias.git
cd gestor-competencias
  

CREATE DATABASE DB_COMPETICIONES CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

cd backend

PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=tu_contraseña
DB_NAME=gestor_competencias
JWT_SECRET=una_clave_secreta

npm install

npm run dev

const mysql = require('mysql');

const connection = mysql.createConnection({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  port: process.env.DB_PORT
});

connection.connect((err) => {
  if (err) throw err;
  console.log('Conectado a la base de datos MySQL');
});

module.exports = connection;

cd ../frontend

REACT_APP_API_URL=http://localhost:3000/api

npm install

npm start


---

✅ Este formato es compatible con la wiki de GitHub (usa Markdown con bloques de código).  
¿Te gustaría que te lo deje en formato `.md` para que lo subas directo?


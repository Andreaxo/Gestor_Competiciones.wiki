<h3>🔧 Tecnología de la Base de Datos</h3>
<table>
  <thead>
    <tr><th>Característica</th><th>Detalle</th></tr>
  </thead>
  <tbody>
    <tr><td>Motor de Base de Datos</td><td>MySQL</td></tr>
    <tr><td>Versión del Servidor</td><td>8.0.39 (Dump generado con 8.0.38)</td></tr>
    <tr><td>Sistema de Gestión de Base de Datos (SGBD)</td><td>MySQL Community Server</td></tr>
    <tr><td>Lenguaje de definición y manipulación</td><td>SQL (Structured Query Language)</td></tr>
    <tr><td>Charset</td><td>utf8mb4 (soporte completo para caracteres Unicode, incluyendo emojis)</td></tr>
    <tr><td>Collation</td><td>utf8mb4_0900_ai_ci (ordenamiento y comparación insensible a mayúsculas y acentos)</td></tr>
    <tr><td>Motor de almacenamiento</td><td>InnoDB (soporta integridad referencial, transacciones y bloqueo a nivel de fila)</td></tr>
  </tbody>
</table>

<h3>💻 Entorno y Configuración</h3>
<table>
  <thead>
    <tr><th>Elemento</th><th>Valor</th></tr>
  </thead>
  <tbody>
    <tr><td>Nombre de la base de datos</td><td>db_competiciones</td></tr>
    <tr><td>Plataforma de desarrollo compatible</td><td>Node.js + Express + React</td></tr>
    <tr><td>Sistema operativo para entorno servidor sugerido</td><td>Ubuntu Server LTS, Windows Server, RedHat, etc.</td></tr>
    <tr><td>Compatibilidad multiplataforma</td><td>Sí, ejecutable en Windows y Linux</td></tr>
    <tr><td>Interfaz gráfica recomendada</td><td>MySQL Workbench o phpMyAdmin</td></tr>
    <tr><td>Manejo de backups y restauración</td><td>Compatible con mysqldump (como en este caso)</td></tr>
  </tbody>
</table>

<h3>📂 Integración y Seguridad</h3>
<table>
  <thead>
    <tr><th>Elemento</th><th>Valor</th></tr>
  </thead>
  <tbody>
    <tr><td>Integración con backend</td><td>Node.js / Express usando librerías como <code>mysql2</code> o <code>sequelize</code></td></tr>
    <tr><td>Hash de contraseñas</td><td>Algunas contraseñas están en texto plano; otras encriptadas usando Bcrypt (<code>$2b$10$...</code>)</td></tr>
    <tr><td>Mecanismos de autenticación sugeridos</td><td>JWT (JSON Web Tokens) o sesiones + Bcrypt para contraseñas</td></tr>
    <tr><td>Conexión segura sugerida</td><td>HTTPS y conexiones seguras a la base de datos (SSL en producción)</td></tr>
  </tbody>
</table>

### DISEÑO DE TABLAS 

![base de datos](https://github.com/user-attachments/assets/18e3d42e-3472-4120-a2a8-4548cf73df99)


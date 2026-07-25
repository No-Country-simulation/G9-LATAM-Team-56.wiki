<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="Guía de Instalación">Guía de Instalación</h1>
<p>Esta guía documenta el proceso completo para clonar, configurar y ejecutar el backend de FinanceAI en un entorno de desarrollo local.</p>

<h2 data-heading="📋 Requisitos Previos">📋 Requisitos Previos</h2>
<p>Antes de comenzar, asegúrate de tener instalado en tu sistema:</p>

| Software       | Versión                 | Propósito                          |
| -------------- | ----------------------- | ---------------------------------- |
| Java JDK       | 21                      | Runtime y compilación del proyecto |
| Maven          | 3.9+                    | Gestión de dependencias y build    |
| MySQL Server   | 8.0+                    | Base de datos relacional           |
| Git            | 2.40+                   | Control de versiones               |
| IDE (opcional) | IntelliJ IDEA / VS Code | Desarrollo y debug                 |

<!--StartFragment--><!-- obsidian --><blockquote>
<p>💡 <strong>Nota:</strong> El proyecto incluye el Maven Wrapper (<code>./mvnw</code>), por lo que no es estrictamente necesario tener Maven instalado globalmente.</p>
</blockquote>
<br>
<h2 data-heading="1. Clonar el Repositorio">1. Clonar el Repositorio</h2>
<h3 data-heading="Desde terminal">Desde terminal</h3>
<pre><code class="language-bash">git clone https://github.com/No-Country-simulation/G9-LATAM-Team-56.git
cd G9-LATAM-Team-56/backend/api
</code></pre>
<h3 data-heading="Desde IntelliJ IDEA">Desde IntelliJ IDEA</h3>
<ol>
<li>Abre IntelliJ IDEA.</li>
<li>Ve a <strong>File > New > Project from Version Control...</strong></li>
<li>Pega la URL: <code>https://github.com/No-Country-simulation/G9-LATAM-Team-56.git</code></li>
<li>Haz clic en <strong>Clone</strong>.</li>
<li>Navega hasta la carpeta <code>backend/api</code> dentro del proyecto.</li>
</ol>
<br>
<h2 data-heading="2. Configurar la Base de Datos MySQL">2. Configurar la Base de Datos MySQL</h2>
<h3 data-heading="2.1 Iniciar el servidor MySQL">2.1 Iniciar el servidor MySQL</h3>
<p>Asegúrate de que tu servidor MySQL esté corriendo. Puedes usar:</p>
<ul>
<li><strong>MySQL Workbench</strong></li>
<li><strong>XAMPP</strong> (iniciar Apache y MySQL)</li>
<li><strong>Terminal:</strong> <code>sudo service mysql start</code> (Linux) o <code>brew services start mysql</code> (macOS)</li>
</ul>
<h3 data-heading="2.2 Crear la base de datos">2.2 Crear la base de datos</h3>
<p>Conéctate a MySQL y ejecuta:</p>
<pre><code class="language-sql">CREATE DATABASE finance_ia;
</code></pre>
<blockquote>
<p>El nombre <code>finance_ia</code> debe coincidir con el configurado en <code>application.properties</code>.</p>
</blockquote>
<br>
<h2 data-heading="3. Configurar Credenciales">3. Configurar Credenciales</h2>
<p>El archivo de configuración se encuentra en:</p>
<pre><code class="language-plain">backend/api/src/main/resources/application.properties
</code></pre>
<h3 data-heading="Opción A: Variables de Entorno (Recomendado)">Opción A: Variables de Entorno (Recomendado)</h3>
<p>Define estas variables en tu sistema o IDE:</p>
<pre><code class="language-bash">export DB_USER=tu_usuario_mysql
export DB_PASSWORD=tu_contraseña_mysql
</code></pre>
<p><strong>En IntelliJ IDEA:</strong></p>
<ol>
<li>Ve a <strong>Run > Edit Configurations...</strong></li>
<li>Selecciona tu configuración de Spring Boot.</li>
<li>En <strong>Environment variables</strong>, añade:</li>
</ol>
<pre><code class="language-plain"> DB_USER=root;DB_PASSWORD=tu_contraseña
</code></pre>
<h3 data-heading="Opción B: Valores directos (Solo para desarrollo local)">Opción B: Valores directos (Solo para desarrollo local)</h3>
<pre><code class="language-properties">spring.datasource.url=jdbc:mysql://localhost/finance_ia
spring.datasource.username=root
spring.datasource.password=tu_contraseña
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
</code></pre>
<blockquote>
<p>⚠️ <strong>No subas credenciales directas al repositorio.</strong> Usa siempre variables de entorno.</p>
</blockquote>
<br>
<h2 data-heading="4. Compilar y Ejecutar">4. Compilar y Ejecutar</h2>
<h3 data-heading="Desde terminal (con Maven Wrapper)">Desde terminal (con Maven Wrapper)</h3>
<pre><code class="language-bash">./mvnw clean install
./mvnw spring-boot:run
</code></pre>
<h3 data-heading="Desde IntelliJ IDEA">Desde IntelliJ IDEA</h3>
<ol>
<li>Abre el archivo <code>ApiApplication.java</code>.</li>
<li>Haz clic en el botón ▶️ verde junto al método <code>main</code>.</li>
<li>O usa la barra superior: <strong>Run > Run 'ApiApplication'</strong>.</li>
</ol>
<br>
<h2 data-heading="5. Verificar que Funciona">5. Verificar que Funciona</h2>
<p>Una vez ejecutado, deberías ver en la consola:</p>
<pre><code class="language-plain">Started ApiApplication in X.XXX seconds
</code></pre>
<p>Prueba el endpoint de prueba:</p>
<pre><code class="language-text">http://localhost:8080/hello
</code></pre>
<p>Respuesta esperada:</p>
<pre><code class="language-text">¡Hola! La API de FinanceAI está funcionando correctamente. 🚀
</code></pre>
<br>
<h2 data-heading="❗ Troubleshooting">❗ Troubleshooting</h2>

| Problema                                                                      | Causa probable                                                                                                                                         | Solución                                                                                                                                               |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Port 8080 was already in use                                                  | Otro proceso usa el puerto                                                                                                                             | Cambia el puerto en application.properties: server.port=8081                                                                                           |
| Access denied for user 'root'@'localhost'                                     | Credenciales incorrectas                                                                                                                               | Verifica DB_USER y DB_PASSWORD                                                                                                                         |
| Unknown database 'finance_ia'                                                 | La BD no existe                                                                                                                                        | Ejecuta CREATE DATABASE finance_ia;                                                                                                                    |
| Failed to configure a DataSource                                              | Falta el driver MySQL                                                                                                                                  | Verifica que spring.datasource.driver-class-name esté configurado                                                                                      |
| MalformedInputException: Input length = 1 (al filtrar application.properties) | El archivo application.properties fue guardado con una codificación distinta a UTF-8 (por ejemplo, al copiar/pegar texto con tildes desde otra fuente) | Reabrir el archivo en el editor, quitar o corregir los caracteres con tilde/ñ problemáticos y guardarlo explícitamente en codificación UTF-8 (sin BOM) |

<br>
<h2 data-heading="📁 Estructura Detallada del Proyecto">📁 Estructura Detallada del Proyecto</h2>
<pre><code class="language-plain">backend/api/
├── pom.xml                          # Dependencias y configuración de build
├── mvnw / mvnw.cmd                  # Maven Wrapper
├── src/
│   ├── main/
│   │   ├── java/com/finance_ia/api/
│   │   │   ├── ApiApplication.java          # Punto de entrada
│   │   │   ├── config/                      # Configuraciones de Spring
│   │   │   ├── controller/                  # Controladores REST (endpoints)
│   │   │   ├── dto/                         # Objetos de Transferencia de Datos
│   │   │   ├── infra/                       # Manejo de excepciones, seguridad
│   │   │   ├── model/                       # Entidades JPA (tablas BD)
│   │   │   ├── repository/                  # Repositorios Spring Data JPA
│   │   │   └── service/                     # Lógica de negocio
│   │   └── resources/
│   │       ├── application.properties       # Configuración de BD y entorno
│   │       └── static / templates/          # Recursos web (si aplica)
│   └── test/                              # Tests unitarios e integración
└── target/                              # Archivos compilados (generado por Maven)
</code></pre><!--EndFragment-->
</body>
</html>

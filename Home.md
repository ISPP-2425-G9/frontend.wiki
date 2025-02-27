<html>
<body>
<!--StartFragment--><html><head></head><body><p>Aquí tienes la documentación para la <strong>Wiki de GitHub</strong> con las políticas de trabajo que mencionaste. Puedes copiar este contenido y agregarlo a la wiki en tu repositorio. 🚀</p>
<hr>
<h3>📖 <strong>Políticas de Trabajo en GitHub</strong></h3>
<p>📌 <strong>Objetivo:</strong><br>
Garantizar una correcta gestión de cambios e incidencias mediante una estructura organizada de <strong>issues, branches, commits, pull requests y GitHub Projects</strong>.</p>
<hr>
<h2>🛠 <strong>Issues</strong></h2>
<p>Para una correcta gestión de cambios e incidencias, utilizaremos diferentes plantillas (<code inline="">.md</code> y <code inline="">.yml</code>) para la creación de historias de usuario, solicitudes de cambio e incidencias.</p>
<h3><strong>1.1. User Stories Template</strong></h3>
<p>📌 <strong>Formato:</strong> Archivo <code inline="">.md</code> con la siguiente información:</p>
<h4>📝 <strong>Formato de la Historia de Usuario</strong></h4>
<ul>
<li><strong>Título:</strong> <code inline="">&lt;IR-XX&gt; &lt;Título de la historia de usuario&gt;</code></li>
<li><strong>Tabla con los siguientes campos:</strong>
<ul>
<li>📌 <strong>Descripción</strong></li>
<li>✅ <strong>Criterios de aceptación</strong></li>
</ul>
</li>
<li><strong>Asignación:</strong>
<ul>
<li>La <strong>issue</strong> se añadirá al <strong>Kanban del proyecto</strong> con las propiedades correctas.</li>
</ul>
</li>
</ul>
<h3><strong>1.2. Issue Template</strong></h3>
<p>Se utilizará la plantilla <strong>Issue template</strong> para aquellas tareas que no correspondan a una historia de usuario específica.<br>
📌 <strong>Debe incluir una pequeña descripción aclaratoria.</strong></p>
<h3><strong>1.3. Bug Report</strong></h3>
<p>Para la gestión de <strong>bugs o errores en la aplicación</strong>, utilizaremos la plantilla <strong>Bug Report Template</strong>, la cual deberá incluir:</p>
<ul>
<li><strong>📌 Descripción del problema</strong></li>
<li><strong>🔄 Pasos para reproducir el problema</strong></li>
<li><strong>✅ Resultado esperado y actual</strong></li>
<li><strong>⚡ Prioridad</strong></li>
<li><strong>📂 Sección para adjuntar archivos (opcional)</strong></li>
<li><strong>💻 Entorno:</strong> (Sistema operativo, navegador y versión de la aplicación)</li>
</ul>
<hr>
<h2>📌 <strong>Projects</strong></h2>
<p>Para un correcto seguimiento de todas las <strong>issues</strong>, utilizamos <strong>GitHub Projects</strong> con un <strong>Kanban</strong> que contiene las siguientes propiedades:</p>
<ul>
<li><strong>Estado:</strong> <code inline="">Backlog</code>, <code inline="">Ready</code>, <code inline="">In Progress</code>, <code inline="">In Review</code>, <code inline="">Done</code></li>
<li><strong>Sprint:</strong> <code inline="">Sprint 1</code>, <code inline="">Sprint 2</code>, <code inline="">Sprint 3</code></li>
<li><strong>Tamaño:</strong> <code inline="">XS</code>, <code inline="">S</code>, <code inline="">M</code>, <code inline="">L</code>, <code inline="">XL</code></li>
<li><strong>Deadline:</strong> (Fecha límite)</li>
</ul>
<hr>
<h2>🌱 <strong>Branching (Estructura de Ramas)</strong></h2>
<p>La estructura de ramas en el repositorio seguirá esta jerarquía:</p>
<ul>
<li><code inline="">main</code> → <strong>Rama de producción</strong></li>
<li><code inline="">release</code> → <strong>Rama de lanzamiento</strong></li>
<li><code inline="">develop</code> → <strong>Rama de desarrollo</strong></li>
<li><strong>Ramas de trabajo</strong> → Para cada <strong>historia de usuario</strong> o <strong>corrección de bug</strong>.</li>
</ul>
<p>📌 <strong>Convención para el nombramiento de ramas:</strong></p>
<ul>
<li>Nombre en <strong>minúsculas</strong>, reemplazando espacios con <code inline="">-</code>.</li>
<li>Formato:
<ul>
<li><code inline="">FR-XX-nombre-de-la-historia</code></li>
<li><code inline="">BUG-XX-descripcion-del-bug</code></li>
</ul>
</li>
</ul>
<p>Ejemplos:</p>
<pre><code>FR-01-user-registration
BUG-01-crash-failure
</code></pre>
<hr>
<h2>📝 <strong>Commits</strong></h2>
<p>Los commits seguirán el estándar <strong>Conventional Commits</strong>:</p>
<p><strong>Formato:</strong></p>
<pre><code class="language-bash">&lt;tipo&gt;: &lt;verbo imperativo&gt; &lt;descripción&gt;
</code></pre>
<p><strong>Tipos de commits:</strong></p>

Tipo | Descripción
-- | --
feat | 🆕 Añadir nueva funcionalidad
fix | 🐛 Corregir un error
chore | 🔧 Mantenimiento o tareas rutinarias
test | 🧪 Añadir o corregir tests
docs | 📖 Cambios en la documentación
ci | 🤖 Cambios en integración continua
style | 🎨 Formateo o cambios de legibilidad
refactor | 🏗 Mejoras en código sin cambiar funcionalidad
revert | ⏪ Revertir un commit anterior


<p>📌 <strong>Ejemplos:</strong></p>
<pre><code>ci: create commits validation
feat: improve profile view
fix: fix bug in message creation
</code></pre>
<hr>
<h2>🔀 <strong>Pull Requests</strong></h2>
<p>Las <strong>Pull Requests (PRs)</strong> deben seguir el mismo formato que las ramas, utilizando el ID de la historia de usuario o el bug correspondiente.</p>
<p>📌 <strong>Ejemplo:</strong></p>
<pre><code>FR-01 - Implement user registration
BUG-03 - Fix crash on login
</code></pre>
<p>📌 <strong>Requisitos antes de aprobar una PR:</strong>
✔ La PR debe tener <strong>revisión por al menos un colaborador</strong>.<br>
✔ Se deben completar los <strong>tests necesarios</strong> antes de mergear.<br>
✔ Asegurar que la PR <strong>cumple con la convención de commits</strong>.</p>
<hr>
<h2>✅ <strong>Resumen</strong></h2>
<p>🚀 <strong>Seguimos estas políticas para mantener un flujo de trabajo ordenado y eficiente en GitHub.</strong><br>
📌 <strong>Usamos GitHub Projects para gestionar tareas, una estructura de branches clara, commits bien formateados y PRs organizadas.</strong></p>
<hr>
<p>📌 <strong>¿Cómo agregar esto a la Wiki en GitHub?</strong></p>
<ol>
<li>Entra a tu repositorio en <strong>GitHub</strong>.</li>
<li>Ve a la pestaña <strong>Wiki</strong>.</li>
<li>Haz clic en <strong>"Create the first page"</strong> (si aún no tienes una wiki).</li>
<li>Copia y pega este contenido.</li>
<li>Guarda los cambios y publícalo. 🚀</li>
</ol>
</body>
</html>

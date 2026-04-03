<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">US-AUTH-01: Registro de Usuario</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Rol:</strong> Visitante (no autenticado)
<strong>Prioridad:</strong> Alta</p>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>"Como visitante, quiero registrar una nueva cuenta para poder acceder a funciones personalizadas como reservas, favoritos y reseñas."</em></p>
</blockquote>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Descripción:</strong>
El visitante completa el formulario de registro con nombre de usuario, email, contraseña y confirmación de contraseña. El sistema valida todos los campos, crea la cuenta y devuelve un Bearer token que inicia sesión inmediatamente.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Precondiciones:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">El usuario no está autenticado.</li>
<li class="whitespace-normal break-words pl-2">El formulario de registro es accesible en la ruta <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/login</code> (pestaña de registro).</li>
<li class="whitespace-normal break-words pl-2">El endpoint <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">POST /api/register</code> está disponible.</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Criterios de Aceptación:</strong></p>
<div class="overflow-x-auto w-full px-2 mb-6">
ID | Dado que... | Cuando... | Entonces...
-- | -- | -- | --
AC1 | Los datos son válidos | El usuario envía el formulario | El sistema retorna HTTP 201 con Bearer token y datos del usuario
AC2 | El username ya existe (sin distinción de mayúsculas) | El usuario envía el formulario | El sistema retorna HTTP 422 con error a nivel de campo
AC3 | El email ya está registrado | El usuario envía el formulario | El sistema retorna HTTP 422 con error a nivel de campo
AC4 | El email no termina en @gmail.com | El usuario envía el formulario | El sistema retorna HTTP 422 indicando que solo se aceptan cuentas Gmail
AC5 | La contraseña tiene menos de 8 caracteres | El usuario envía el formulario | El sistema retorna HTTP 422
AC6 | La contraseña tiene más de 15 caracteres | El usuario envía el formulario | El sistema retorna HTTP 422
AC7 | Las contraseñas no coinciden | El usuario envía el formulario | El sistema retorna HTTP 422
AC8 | El username contiene caracteres especiales | El usuario envía el formulario | El sistema retorna HTTP 422 (solo alfanumérico)
AC9 | El username tiene menos de 3 caracteres | El usuario envía el formulario | El sistema retorna HTTP 422
AC10 | Algún campo requerido está vacío | El usuario envía el formulario | El sistema retorna HTTP 422
AC11 | El registro fue exitoso | El token es retornado | El token otorga acceso a rutas protegidas inmediatamente

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Endpoints:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">POST /api/contacts</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">POST /api/messages</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GET /api/contacts</code> (solo admin)</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Notas / Restricciones:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">La tabla <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">contacts</code> soporta <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">user_id</code> nullable para envíos de visitantes.</li>
<li class="whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GET /api/contacts</code> es de acceso exclusivo para admins.</li></ul><!--EndFragment-->
</body>
</html>
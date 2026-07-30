<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="REGLAS DE NEGOCIO, CÁLCULOS Y RECOMENDACIONES">REGLAS DE NEGOCIO, CÁLCULOS Y RECOMENDACIONES</h1>
<h2 data-heading="3.1. Cálculo de Ratios e Indicadores Financieros">3.1. Cálculo de Ratios e Indicadores Financieros</h2>
<p>Antes de evaluar la salud financiera, el sistema calcula 5 indicadores clave a partir de las transacciones clasificadas y los datos del usuario:</p>
<ol>
<li>Gasto_Total = Suma de todos los valores de transacciones</li>
<li><strong>Gasto por Categoría (<span class="math math-inline">G_c</span>):</strong> Suma de valores de transacciones en cada categoría.    </li>
<li><strong>Porcentaje de Gasto por Categoría (<span class="math math-inline">\%G_c</span>):</strong> (<span class="math math-inline">G_c</span> / Ingreso) x 100   </li>
<li><strong>Ratio de Gastos Fijos (<span class="math math-inline">R_{\text{fijos}}</span>):</strong> Métrica decimal que indica qué proporción del ingreso absorben los compromisos fijos, pertenecientes a la categoría hogar:<br>
<span class="math math-inline">R_{\text{fijos}}</span> = Gastos_fijos / Ingreso_Mensual</li>
<li><strong>%Entretenimiento</strong> = (Gasto_Entretenimiento / Ingreso_Mensual) * 100<br>
<strong>Gasto en Ocio / Estilo de Vida:</strong> Se evalúa sumando <code>Entretenimiento</code> + <code>Restaurant</code> (comidas fuera de casa/ocio gastronómico).</li>
</ol>
<h2 data-heading="3.2. Puntaje de Salud Financiera (Score: 0 - 100)">3.2. Puntaje de Salud Financiera (Score: 0 - 100)</h2>
<p>El sistema utiliza una <strong>metodología de penalización progresiva</strong>. Se inicia con un puntaje perfecto de <strong>100 puntos</strong> y se aplican deducciones según 4 factores de riesgo financiero:</p>
<p><span class="math math-block">\text{Puntaje} = 100 - (P_{\text{Endeudamiento}} + P_{\text{Ahorro}} + P_{\text{Entretenimiento}} + P_{\text{Gastos Fijos}})</span></p>
<h3 data-heading="Tablas de Penalizaciones:">Tablas de Penalizaciones:</h3>
<ul>
<li>
<p><strong><span class="math math-inline">P_{\text{Endeudamiento}}</span> (Nivel de Endeudamiento):</strong></p>
<ul>
<li><span class="math math-inline">> 50\% \implies 30 \text{ pts}</span></li>
<li><span class="math math-inline">30\% - 50\% \implies 20 \text{ pts}</span></li>
<li><span class="math math-inline">15\% - 30\% \implies 10 \text{ pts}</span></li>
<li><span class="math math-inline">&#x3C; 15\% \implies 0 \text{ pts}</span></li>
</ul>
</li>
<li>
<p><strong><span class="math math-inline">P_{\text{Ahorro}}</span> (Frecuencia de Ahorro):</strong></p>
<ul>
<li><code>"Baja"</code> <span class="math math-inline">\implies 20 \text{ pts}</span></li>
<li><code>"Media"</code> <span class="math math-inline">\implies 10 \text{ pts}</span></li>
<li><code>"Alta"</code> <span class="math math-inline">\implies 0 \text{ pts}</span></li>
</ul>
</li>
<li>
<p><strong><span class="math math-inline">P_{\text{Entretenimiento}}</span> (% de Ingreso gastado en Ocio):</strong></p>
<ul>
<li><span class="math math-inline">> 30\% \implies 15 \text{ pts}</span></li>
<li><span class="math math-inline">20\% - 30\% \implies 8 \text{ pts}</span></li>
<li><span class="math math-inline">&#x3C; 20\% \implies 0 \text{ pts}</span></li>
</ul>
</li>
<li>
<p><strong><span class="math math-inline">P_{\text{Gastos Fijos}}</span> (Ratio de Gastos Fijos):</strong></p>
<ul>
<li><span class="math math-inline">> 0.50 \implies 10 \text{ pts}</span></li>
<li><span class="math math-inline">0.40 - 0.50 \implies 5 \text{ pts}</span></li>
<li><span class="math math-inline">&#x3C; 0.40 \implies 0 \text{ pts}</span></li>
</ul>
</li>
</ul>
<blockquote>
<p><strong>Ajuste de Fronteras:</strong> </p>
<ul>
<li>Si <span class="math math-inline">\text{Puntaje} &#x3C; 0 \implies \text{Puntaje} = 0</span>. </li>
<li>Si <span class="math math-inline">\text{Puntaje} > 100 \implies \text{Puntaje} = 100</span>.</li>
</ul>
</blockquote>
<h2 data-heading="3.3. Asignación de Perfil Financiero y Probabilidad">3.3. Asignación de Perfil Financiero y Probabilidad</h2>
<h3 data-heading="Perfiles Financieros:">Perfiles Financieros:</h3>
<ul>
<li><strong>Saludable (<span class="math math-inline">80 - 100 \text{ pts}</span>):</strong> Excelente hábitos de ahorro y control de riesgos.</li>
<li><strong>En observación (<span class="math math-inline">50 - 79 \text{ pts}</span>):</strong> Hábitos estables pero vulnerabilidades identificadas.</li>
<li><strong>En riesgo (<span class="math math-inline">0 - 49 \text{ pts}</span>):</strong> Compromiso financiero severo; requiere intervención urgente.</li>
</ul>
<h3 data-heading="Probabilidad de Clasificación (Nivel de Confianza):">Probabilidad de Clasificación (Nivel de Confianza):</h3>
<p>Calcula la cercanía del puntaje a la frontera del perfil. Un valor cercano a <span class="math math-inline">0.50</span> indica borde de categoría; un valor cercano a <span class="math math-inline">0.95</span> indica alta certeza.</p>
<p><span class="math math-block">\text{Probabilidad} (P) = \begin{cases} 0.5 + \frac{\text{Puntaje} - 80}{40} &#x26; \text{si Perfil = Saludable} \\ 0.5 + \frac{80 - \text{Puntaje}}{60} &#x26; \text{si Perfil = En observación} \\ 0.5 + \frac{50 - \text{Puntaje}}{100} &#x26; \text{si Perfil = En riesgo} \end{cases}</span></p>
<blockquote>
<p><em>(Restricción: Truncar obligatoriamente en el rango <span class="math math-inline">[0.50, 0.95]</span>).</em></p>
</blockquote>
<h2 data-heading="3.4. Motor de Recomendaciones Personalizadas">3.4. Motor de Recomendaciones Personalizadas</h2>
<p>El motor evalúa las reglas en orden de severidad. Genera una lista de <strong>máximo 5 recomendaciones claras y accionables</strong> (priorizando niveles Alta y Media).</p>

Prioridad | Condición (Regla) | Recomendación Generada al Usuario
-- | -- | --
Alta | Gasto_Total > Ingreso | "Alerta crítica: Tus gastos superan tus ingresos este mes. Revisa inmediatamente tus consumos opcionales."
Alta | Nivel_Endeudamiento > 50% | "Atención: Más de la mitad de tu sueldo se va en deudas. Prioriza consolidar o reestructurar tus créditos."
Alta | Nivel_Endeudamiento > 30% | "Nivel de deuda elevado. Evita asumir nuevos compromisos crediticios hasta reducir saldos pendientes."
Alta | Frecuencia_Ahorro == "Baja" | "Crea un hábito: Configura una transferencia automática del 10% de tu sueldo a una cuenta de ahorro al cobrar."
Alta | %(Entretenimiento + Restaurant) > 30% | "Tus gastos en salidas, restaurantes y entretenimiento superan el 30% de tu ingreso. Reduce salidas para liberar presupuesto."
Media | Ratio_Gastos_Fijos (Hogar) > 50% | "Tus gastos de Hogar (alquiler/servicios) consumen más del 50% de tu ingreso. Revisa eficientar consumos básicos."
Media | Frecuencia_Ahorro == "Media" | "Vas por buen camino. Intenta elevar tu frecuencia de ahorro a 'Alta' para consolidar tu fondo de emergencias."
Media | %Restaurant > 15% | "Detectamos un gasto elevado en comer fuera (Restaurant). Cocinar en casa entre semana te generará un ahorro significativo."
Media | %Alimentacion > 30% | "Gastos altos en supermercado: Planifica tus compras de Alimentación con una lista cerrada para evitar compras impulsivas."
Media | %Vestuario > 15% | "Atención a compras en Vestuario: Prioriza compras planificadas o de temporada frente a compras por impulso."
Media | %Electronicos > 15% | "Identificamos compras relevantes en Electrónicos. Procura diferir estos bienes duraderos a cuotas sin interés o ahorrar previamente."
Media | %Transporte > 15% | "Optimiza tu Transporte: Evalúa alternativas de transporte público o viajes compartidos en días laborales."
Media | %Otros > 20% | "Tienes un porcentaje alto en compras variadas (ej. Amazon/Otros). Revisa tus estados de cuenta para identificar gastos hormiga."
Baja | (Sin alertas críticas) | "¡Excelente salud financiera! Continúa manteniendo tus buenos hábitos de gasto y ahorro."

<!--EndFragment-->
</body>
</html>
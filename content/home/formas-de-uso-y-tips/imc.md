+++
title = "Calculadora Índice de masa corporal"
description = "Calculadora Índice de masa corporal by RexMar thanks to Qwen"
date = "2026-12-08"
author = "legar"
aliases = ["/imc"]

[taxonomies]

tags = ["rexmar", "agua de mar", "Perú", "IMC", "biología", "salud", "ciencia"]
+++

# Calculadora IMC  Índice de masa muscular RexMar

{% raw %}
<style>
  .imc-calc{font-family:system-ui,sans-serif;max-width:350px;margin:2em auto;padding:1.5em;border:1px solid #444;border-radius:8px;background:#1e1e1e;color:#eee;}
  .imc-calc h3{margin-top:0;text-align:center;}
  .imc-calc label{display:block;margin-top:1em;font-weight:bold;}
  .imc-calc input,.imc-calc select{width:100%;padding:.5em;margin-top:.3em;box-sizing:border-box;background:#2d2d2d;color:#eee;border:1px solid #555;border-radius:4px;}
  .imc-calc button{margin-top:1.5em;width:100%;padding:.7em;background:#3b82f6;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold;}
  .imc-calc button:hover{background:#2563eb;}
  .imc-res{margin-top:1em;text-align:center;font-size:1.1em;}
  .imc-leyenda{margin-top:1.5em;padding:1em;background:#2d2d2d;border-radius:4px;font-size:.9em;}
  .imc-leyenda h4{margin:0 0 .5em 0;text-align:center;}
  .imc-leyenda ul{list-style:none;padding:0;margin:0;}
  .imc-leyenda li{padding:.3em 0;border-bottom:1px solid #444;}
  .imc-leyenda li:last-child{border-bottom:none;}
  .imc-leyenda span{font-weight:bold;}
</style>

<div class="imc-calc">
  <h3>Calculadora de IMC</h3>
  <label>Sistema:
    <select id="imc-unit">
      <option value="metric">Métrico (kg / cm)</option>
      <option value="imperial">Imperial (lb / in)</option>
    </select>
  </label>
  <label id="imc-w-label">Peso (kg):</label>
  <input type="number" id="imc-w" placeholder="Ej: 75" min="0">
  <label id="imc-h-label">Altura (cm):</label>
  <input type="number" id="imc-h" placeholder="Ej: 175" min="0">
  <button onclick="calcIMC()">Calcular</button>
  <div class="imc-res" id="imc-res"></div>
  
  <div class="imc-leyenda">
    <h4>Clasificación OMS</h4>
    <ul>
      <li><span>&lt; 18.5:</span> Bajo peso</li>
      <li><span>18.5 - 24.9:</span> Normal</li>
      <li><span>25.0 - 29.9:</span> Sobrepeso</li>
      <li><span>30.0 - 34.9:</span> Obesidad grado I</li>
      <li><span>35.0 - 39.9:</span> Obesidad grado II</li>
      <li><span>≥ 40.0:</span> Obesidad grado III</li>
    </ul>
  </div>
</div>

<script>
  const u=document.getElementById('imc-unit'),wl=document.getElementById('imc-w-label'),hl=document.getElementById('imc-h-label');
  u.onchange=()=>{const m=u.value==='metric';wl.textContent=m?'Peso (kg):':'Peso (lb):';hl.textContent=m?'Altura (cm):':'Altura (in):';};
  
  function calcIMC(){
    const w=+document.getElementById('imc-w').value,h=+document.getElementById('imc-h').value,r=document.getElementById('imc-res');
    if(!w||!h){r.textContent='Ingrese valores válidos.';return;}
    let imc=u.value==='metric'?w/((h/100)**2):703*(w/(h**2));
    let cat=imc<18.5?'Bajo peso':imc<25?'Normal':imc<30?'Sobrepeso':imc<35?'Obesidad grado I':imc<40?'Obesidad grado II':'Obesidad grado III';
    r.innerHTML=`IMC: <strong>${imc.toFixed(1)}</strong><br>${cat}`;
  }
</script>
{% endraw %}


# ***El Índice de Masa Corporal (IMC): Qué es, su Importancia y sus Limitaciones**

***El Índice de Masa Corporal (IMC), a menudo denominado por sus siglas en inglés *BMI* (*Body Mass Index*), es la herramienta antropométrica más utilizada a nivel mundial para evaluar el estado ponderal de las personas. Aunque fue desarrollado en el siglo XIX por el matemático Adolphe Quetelet, sigue siendo el estándar de oro en salud pública para realizar cribados rápidos sobre el peso corporal.**


## ***1. ¿Qué es el IMC y cómo se calcula?**

***El IMC es una fórmula matemática sencilla que establece una relación entre el peso total de una persona y su estatura. Es importante destacar que el IMC no mide la grasa corporal de forma directa, sino que ofrece un valor numérico que sirve como indicador de categoría de peso.**

***La fórmula es:**

***$$IMC = \\frac\{\\text\{Peso (kg)\}\}\{\\text\{Estatura\}^2 (\\text\{m\}^2)\}$$**

### ***Clasificación estándar (OMS)**

***La Organización Mundial de la Salud (OMS) utiliza estos rangos para clasificar a los adultos:**

- ***Bajo peso: Menor a 18.5**

- ***Peso normal: 18.5 – 24.9**

- ***Sobrepeso: 25.0 – 29.9**

- ***Obesidad: 30.0 o superior**


## ***2. Importancia clínica y epidemiológica**

***La importancia del IMC no reside en su precisión diagnóstica individual, sino en su valor estadístico y preventivo. Su uso masivo permite:**

1. ***Cribado poblacional: Identificar tendencias de salud en comunidades, facilitando el diseño de políticas públicas contra la obesidad y la desnutrición.**

2. ***Correlación de riesgos: Existe una relación estadística sólida entre un IMC fuera del rango "normal" y el aumento del riesgo de padecer enfermedades crónicas como la diabetes tipo 2, la hipertensión arterial, dislipidemias y problemas osteoarticulares.**

3. ***Punto de partida clínico: En una consulta médica, el IMC sirve como una primera señal de alerta que debe ser validada con análisis de sangre, presión arterial y otros marcadores metabólicos.**


## ***3. Limitaciones: Por qué el IMC no cuenta toda la historia**

***A pesar de su utilidad, el IMC presenta limitaciones críticas que los profesionales de la salud deben considerar para no emitir juicios clínicos erróneos:**

- ***Composición corporal ignorada: El IMC no distingue entre masa magra (músculo) y masa grasa. Un deportista con alta densidad muscular puede presentar un IMC alto que lo clasifique incorrectamente como "obeso", sin que exista un riesgo real para su salud.**

- ***Distribución de la grasa: Es un indicador "ciego" respecto a la grasa visceral (la que rodea los órganos abdominales). La ciencia médica actual confirma que la grasa visceral es metabólicamente mucho más peligrosa que la grasa subcutánea en extremidades, y el IMC no puede detectar esta diferencia.**

- ***Variaciones demográficas: La edad, el sexo y el origen étnico influyen en cómo se distribuye la grasa y qué nivel de masa muscular es saludable. Por ejemplo, en adultos mayores, la pérdida de masa muscular (sarcopenia) puede enmascarar riesgos metabólicos bajo un IMC supuestamente "normal".**


## ***4. Indicadores complementarios para una visión integral**

***Debido a que el IMC es una herramienta incompleta, la medicina moderna recomienda combinarlo con mediciones más específicas para obtener una imagen real de la salud metabólica:**

1. ***Perímetro de cintura: Es un predictor mucho más preciso del riesgo cardiovascular. Un exceso de grasa abdominal es un marcador clínico directo de resistencia a la insulina y riesgo cardíaco.**

2. ***Índice Cintura-Altura (ICA): Se considera una métrica superior al IMC, ya que ajusta el perímetro abdominal a la estatura del individuo.**

3. ***Bioimpedancia y DEXA: Técnicas avanzadas que permiten conocer el porcentaje exacto de grasa corporal y masa muscular.**


## ***5. Referencias científicas y recursos de interés**

***Para profundizar en el análisis clínico del IMC y su contexto actual, puedes consultar las siguientes fuentes:**

- ***[Organización Mundial de la Salud (OMS): Obesidad y sobrepeso](https://www.who.int/es/news-room/fact-sheets/detail/obesity-and-overweight) – Información oficial sobre los criterios de salud globales.**

- ***[PubMed: Limitaciones del IMC como indicador de obesidad](https://pubmed.ncbi.nlm.nih.gov/15840509/) – Análisis crítico sobre por qué el IMC no refleja fielmente la salud metabólica individual.**

- ***[PubMed Central: Revisión sobre composición corporal y mortalidad](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4011081/) – Un estudio sistemático sobre la paradoja del peso y el riesgo de mortalidad.**

- ***[Harvard T.H. Chan School of Public Health: ¿Es preciso el IMC?](https://www.hsph.harvard.edu/obesity-prevention-source/obesity-definition/is-bmi-accurate/) – Un artículo educativo que explora las áreas donde el IMC falla como métrica de salud.**


### ***Conclusión**

***El Índice de Masa Corporal es una brújula rápida y accesible para obtener una visión general, pero no es un diagnóstico final. Para gestionar tu salud, no te centres únicamente en un número. Considera tu composición corporal total, tus hábitos de actividad física y, sobre todo, consulta con profesionales que utilicen medidas complementarias —como el perímetro de cintura y analíticas sanguíneas— para ofrecerte una valoración verdadera de tu bienestar.**

<div align="center">

[ir a Inicio](/)

</div>

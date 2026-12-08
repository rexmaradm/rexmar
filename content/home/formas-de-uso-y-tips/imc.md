+++
title = "Calculadora Índice de masa muscular"
description = "Calculadora Índice de masa muscular by RexMar thanks to Qwen"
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

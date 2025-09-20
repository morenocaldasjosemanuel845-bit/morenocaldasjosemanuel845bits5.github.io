<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Problema 6.14 - Tanque presurizado</title>
    <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
    <script id="MathJax-script" async
        src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
    </script>
    <style>
        body { font-family: 'Helvetica Neue', Arial, sans-serif; margin: 20px; line-height: 1.6; color: #333; }
        .line { margin: 15px 0; }
        .eq { color: #004d99; font-size: 1.1em; padding: 5px; border-left: 3px solid #007BFF; background-color: #f9f9f9; }
        .resultado { font-weight: bold; color: #28a745; margin-top: 20px; font-size: 1.2em; text-align: center; }
        #nextBtn {
            margin-top: 20px;
            padding: 12px 25px;
            background-color: #007BFF;
            border: none;
            color: white;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.3s ease;
        }
        #nextBtn:hover { background-color: #0056b3; }
        .problema {
            background: #e9ecef;
            border: 1px solid #ced4da;
            padding: 20px;
            margin-bottom: 25px;
            border-radius: 8px;
        }
        h2 { border-bottom: 2px solid #007BFF; padding-bottom: 10px; color: #007BFF; }
    </style>
</head>
<body>
    <h2>Problema de ejemplo 6.14 - Tanque presurizado</h2>
    <div class="problema">
        <p>
            Con base en un sistema similar al que se muestra en la figura 6.13, 
            calcule la presión del aire requerida por encima del agua para hacer que el chorro se eleve hasta 
            \[40.0 \ \text{ft}\] desde la boquilla.  
            La profundidad es \[h = 6.0 \ \text{ft}\].
        </p>
    </div>

    <div id="solution"></div>
    <button id="nextBtn">Mostrar siguiente paso</button>

    <script>
        const pasos = [
            // --- PARTE 1: Ecuación de Bernoulli ---
            {tipo:"intro", texto:"1) Aplique la ecuación de Bernoulli entre el punto 1 (superficie del agua en el tanque) y el punto 3 (la altura máxima del chorro):"},
            {tipo:"eq", linea:0, partes:["\\frac{p_1}{\\gamma} + z_1 + \\frac{v_1^2}{2g} = \\frac{p_3}{\\gamma} + z_3 + \\frac{v_3^2}{2g}"]},

            {tipo:"intro", texto:"2) Simplificamos los términos. La presión manométrica en el punto 3 es cero \\(p_3 = 0\\) ya que el chorro está expuesto a la atmósfera. La velocidad del agua en el punto 1 es cero \\(v_1 = 0\\) porque la superficie del líquido baja muy lentamente. En el punto de máxima altura, la velocidad del chorro es cero \\(v_3 = 0\\)."},
            {tipo:"eq", linea:1, partes:["\\frac{p_1}{\\gamma} + z_1 = z_3"]},

            {tipo:"intro", texto:"3) Reorganizamos la ecuación para despejar la presión \\(p_1\\):"},
            {tipo:"eq", linea:2, partes:["p_1 = \\gamma(z_3 - z_1)"]},

            {tipo:"intro", texto:"4) Determinamos la diferencia de elevación \\((z_3 - z_1)\\). La altura total del chorro es \\(40.0 \\, \\text{ft}\\). La profundidad del agua en el tanque es \\(6.0 \\, \\text{ft}\\). La diferencia de elevación es la suma de estas dos distancias:"},
            {tipo:"eq", linea:3, partes:["z_3 - z_1 = 40.0 \\, \\text{ft} + 6.0 \\, \\text{ft} = 46.0 \\, \\text{ft}"]},

            {tipo:"intro", texto:"5) Usamos el peso específico del agua, \\(\\gamma = 62.4 \\, \\tfrac{\\text{lb}}{\\text{ft}^3}\\), para calcular la presión \\(p_1\\):"},
            {tipo:"eq", linea:4, partes:["p_1 = \\left(62.4 \\, \\tfrac{\\text{lb}}{\\text{ft}^3}\\right)(46.0 \\, \\text{ft}) = 2870.4 \\, \\tfrac{\\text{lb}}{\\text{ft}^2} \\, (\\text{psf})"]},

            {tipo:"intro", texto:"6) Finalmente, convertimos el resultado de \\(\\tfrac{\\text{lb}}{\\text{ft}^2}\\) a \\(\\tfrac{\\text{lb}}{\\text{in}^2}\\) (psi). Sabemos que \\(1 \\, \\text{ft}^2 = 144 \\, \\text{in}^2\\):"},
            {tipo:"eq", linea:5, partes:["p_1 = \\tfrac{2870.4 \\, \\text{lb/ft}^2}{144 \\, \\text{in}^2/\\text{ft}^2} = 19.93 \\, \\text{lb/in}^2 \\, (\\text{psi})"]},

            {tipo:"final", texto:"Resultado: <br><strong>La presión del aire requerida es 19.93 psi.</strong>"}
        ];

        const contenedor = document.getElementById('solution');
        const lineas = [];
        let pasoActual = 0;

        document.getElementById('nextBtn').addEventListener('click', () => {
            if(pasoActual >= pasos.length){
                alert("Ya se mostró toda la solución.");
                document.getElementById('nextBtn').style.display = 'none';
                return;
            }
            const paso = pasos[pasoActual];

            if(paso.tipo === "intro"){
                const p = document.createElement('p');
                p.className = 'line';
                p.innerHTML = paso.texto;
                contenedor.appendChild(p);
            } else if(paso.tipo === "eq"){
                const p = document.createElement('p');
                p.className = 'line eq';
                p.dataset.linea = paso.linea;
                p.innerHTML = `\\[ ${paso.partes.join(' ')} \\]`;
                contenedor.appendChild(p);
                lineas[paso.linea] = {elemento: p, partes:[...paso.partes]};
            } else if(paso.tipo === "add"){
                const linea = lineas[paso.linea];
                if (linea) {
                    linea.partes.push(paso.texto);
                    linea.elemento.innerHTML = `\\[ ${linea.partes.join(' ')} \\]`;
                }
            } else if (paso.tipo === "final") {
                const p = document.createElement('p');
                p.className = 'resultado';
                p.innerHTML = paso.texto;
                contenedor.appendChild(p);
            }
            MathJax.typesetPromise();
            pasoActual++;
        });
    </script>
</body>
</html>

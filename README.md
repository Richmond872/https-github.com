<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aviator Analytics</title>
    <style>
        body { background-color: #020617; color: #ffffff; font-family: sans-serif; padding: 24px; margin: 0; }
        .container { max-width: 450px; margin: 0 auto; display: flex; flex-direction: column; gap: 24px; }
        h1 { color: #ef4444; text-align: center; font-size: 28px; font-weight: 900; letter-spacing: 2px; margin: 20px 0 0 0; }
        .screen { background-color: #0f172a; border: 1px solid #1e293b; border-radius: 16px; padding: 24px; text-align: center; }
        .label { font-size: 11px; text-transform: uppercase; color: #64748b; letter-spacing: 2px; display: block; margin-bottom: 8px; }
        #multiplier { font-size: 54px; font-weight: 900; font-family: monospace; color: #f87171; transition: color 0.2s; }
        #status { font-size: 13px; font-weight: bold; text-transform: uppercase; color: #94a3b8; height: 16px; margin-top: 8px; }
        button { w-width: 100%; background-color: #dc2626; color: white; font-size: 16px; font-weight: bold; padding: 16px; border: none; border-radius: 12px; cursor: pointer; transition: background 0.2s; box-shadow: 0 10px 15px -3px rgba(220, 38, 38, 0.3); width: 100%; }
        button:hover { background-color: #b91c1c; }
        button:disabled { opacity: 0.5; cursor: not-allowed; }
        .history-box { background-color: #0f172a; border: 1px solid #1e293b; border-radius: 16px; padding: 20px; }
        h3 { font-size: 12px; color: #94a3b8; text-transform: uppercase; margin: 0 0 16px 0; letter-spacing: 1px; }
        #history { display: flex; flex-wrap: wrap; gap: 8px; font-family: monospace; font-size: 13px; font-weight: bold; }
        .badge { padding: 6px 12px; border-radius: 6px; border: 1px solid; }
        .low { bg-color: rgba(30, 58, 138, 0.3); color: #60a5fa; border-color: #1e3a8a; }
        .high { bg-color: rgba(76, 29, 149, 0.3); color: #c084fc; border-color: #4c1d95; }
    </style>
</head>
<body>
    <div class="container">
        <h1>AVIATOR ANALYTICS</h1>
        
        <div class="screen">
            <span class="label">Multiplicateur Actuel</span>
            <div id="multiplier">1.00x</div>
            <div id="status">Prêt pour le décollage</div>
        </div>

        <button id="btn" onclick="startFlight()">Lancer l'avion 🚀</button>

        <div class="history-box">
            <h3>Derniers crashs simulés</h3>
            <div id="history"></div>
        </div>
    </div>

    <script>
        let isFlying = false;
        function startFlight() {
            if(isFlying) return;
            isFlying = true;
            const btn = document.getElementById('btn');
            const status = document.getElementById('status');
            const mult = document.getElementById('multiplier');
            
            btn.disabled = true;
            status.innerText = "En plein vol...";
            status.style.color = "#f59e0b";
            mult.style.color = "#f87171";
            
            let current = 1.00;
            let time = 0;
            const target = Math.random() < 0.03 ? 1.00 : parseFloat((0.97 / (1 - Math.random())).toFixed(2));

            const interval = setInterval(() => {
                time += 1;
                current = parseFloat((Math.pow(1.06, time)).toFixed(2));
                
                if (current >= target) {
                    clearInterval(interval);
                    mult.innerText = target.toFixed(2) + "x";
                    mult.style.color = "#dc2626";
                    status.innerText = "Flew Away !";
                    status.style.color = "#dc2626";
                    
                    const span = document.createElement('span');
                    span.className = `badge ${target >= 2 ? 'high' : 'low'}`;
                    span.style.backgroundColor = target >= 2 ? 'rgba(76, 29, 149, 0.3)' : 'rgba(30, 58, 138, 0.3)';
                    span.style.color = target >= 2 ? '#c084fc' : '#60a5fa';
                    span.style.borderColor = target >= 2 ? '#4c1d95' : '#1e3a8a';
                    span.innerText = target.toFixed(2) + "x";
                    document.getElementById('history').prepend(span);

                    isFlying = false;
                    btn.disabled = false;
                } else {
                    mult.innerText = current.toFixed(2) + "x";
                }
            }, 150);
        }
    </script>
</body>
</html>

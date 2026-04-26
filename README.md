<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Reporte: Simulacro 4</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        
        :root {
            --primario: #1a237e; --acento: #3d5afe; --fondo: #f8fafc;
            --blanco: #ffffff; --texto: #1e293b;
            --sob: #10b981; --nor: #f59e0b; --baj: #f97316; --cri: #ef4444;
        }

        body { font-family: 'Inter', 'Segoe UI', sans-serif; background: var(--fondo); color: var(--texto); margin: 0; }
        
        .auth-screen { position: fixed; inset: 0; background: linear-gradient(135deg, var(--primario), var(--acento)); display: flex; justify-content: center; align-items: center; z-index: 2000; }
        .auth-card { background: var(--blanco); padding: 40px; border-radius: 24px; width: 380px; text-align: center; box-shadow: 0 20px 25px -5px rgba(0,0,0,0.1); }
        .auth-card input { width: 100%; padding: 14px; margin: 10px 0; border: 1.5px solid #e2e8f0; border-radius: 12px; font-size: 1rem; }
        .btn-login { background: var(--acento); color: white; border: none; width: 100%; padding: 14px; border-radius: 12px; cursor: pointer; font-weight: 700; }

        .app { padding: 30px; max-width: 1500px; margin: auto; }
        .header { background: var(--blanco); padding: 20px; border-radius: 20px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 25px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05); }

        .creds-top-panel { background: #f0fdf4; border: 1px solid #bbf7d0; padding: 20px; border-radius: 20px; margin-bottom: 25px; display: none; }
        .creds-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 10px; max-height: 200px; overflow-y: auto; padding: 10px; background: white; border-radius: 12px; }
        .cred-item { font-size: 0.8rem; border-bottom: 1px solid #f1f5f9; padding: 5px; }

        .admin-box { background: #eef2ff; padding: 20px; border-radius: 20px; margin-bottom: 25px; border: 2px dashed var(--acento); display: none; text-align: center; }
        
        .tabs { display: flex; gap: 15px; overflow-x: auto; padding-bottom: 15px; margin-bottom: 25px; }
        .tab-wrapper { background: var(--blanco); padding: 15px; border-radius: 18px; min-width: 180px; border: 2px solid transparent; box-shadow: 0 4px 6px rgba(0,0,0,0.05); transition: 0.3s; text-align: center; }
        .tab-wrapper.active { border-color: var(--acento); background: #f0f3ff; }
        .tab-actions { display: flex; justify-content: center; gap: 8px; margin-top: 10px; }
        
        .btn-icon { border: none; padding: 8px; border-radius: 8px; cursor: pointer; font-size: 1rem; transition: 0.2s; }
        .btn-view { background: var(--acento); color: white; width: 100%; margin-bottom: 5px; font-weight: bold; padding: 8px; border-radius: 8px; border: none; cursor: pointer; }
        .btn-exp { background: #e0e7ff; color: var(--primario); }
        .btn-del { background: #fee2e2; color: var(--cri); }

        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 15px; margin-bottom: 25px; }
        .stat-card { background: var(--blanco); padding: 20px; border-radius: 18px; text-align: center; box-shadow: 0 4px 6px rgba(0,0,0,0.05); }
        .stat-card h5 { margin: 0; color: #64748b; text-transform: uppercase; font-size: 0.75rem; }
        .stat-card .val { font-size: 1.8rem; font-weight: 800; color: var(--primario); margin: 5px 0; }
        .stat-card .desv { font-size: 0.7rem; color: var(--cri); font-weight: 700; background: #fff1f2; padding: 2px 8px; border-radius: 10px; display: inline-block; }

        .charts { display: grid; grid-template-columns: 1fr 2.5fr; gap: 25px; margin-bottom: 25px; }
        .chart-card { background: var(--blanco); padding: 25px; border-radius: 24px; box-shadow: 0 10px 15px rgba(0,0,0,0.05); min-height: 400px; }

        .card-table { background: var(--blanco); padding: 25px; border-radius: 24px; box-shadow: 0 10px 15px rgba(0,0,0,0.05); }
        table { width: 100%; border-collapse: collapse; }
        th { padding: 12px; font-size: 0.75rem; color: #94a3b8; text-transform: uppercase; border-bottom: 1px solid #f1f5f9; }
        td { padding: 12px; border-bottom: 1px solid #f8fafc; text-align: center; font-size: 0.9rem; }

        .badge { padding: 5px 12px; border-radius: 99px; font-weight: 700; font-size: 0.65rem; }
        .sob { background: #d1fae5; color: #065f46; }
        .nor { background: #fef3c7; color: #92400e; }
        .baj { background: #ffedd5; color: #9a3412; }
        .cri { background: #fee2e2; color: #991b1b; }

        @media print { .no-print, .auth-screen, .creds-top-panel, .tabs, .admin-box { display: none !important; } }
    
        .no-print, .auth-screen, .creds-top-panel, .tabs, .admin-box { display:none !important; }
        .export-header { display: flex; justify-content: space-between; align-items: center; background: white; padding: 20px; border-radius: 20px; margin-bottom: 25px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); }
        .btn-print { padding: 10px 20px; background: var(--acento); color: white; border: none; border-radius: 10px; cursor: pointer; font-weight: bold; }
    </style>
</head>
<body>
    <div class="app">
        <div class="export-header">
            <h2 style="margin:0; color: var(--primario)">Reporte Académico: Simulacro 4</h2>
            <button class="btn-print no-print" onclick="window.print()">Imprimir / Guardar PDF</button>
        </div>
        <div id="statsGrid" class="stats-grid"></div>
        <div class="charts">
            <div class="chart-card"><canvas id="pieChart"></canvas></div>
            <div class="chart-card"><canvas id="barChart"></canvas></div>
        </div>
        <div class="card-table">
            <h3>Ranking Detallado</h3>
            <table>
                <thead>
                    <tr>
                        <th>Pos</th><th style="text-align:left">Estudiante</th>
                        <th>LEC</th><th>MAT</th><th>SOC</th><th>NAT</th><th>ING</th>
                        <th style="color:var(--acento)">GLOBAL</th><th>NIVEL</th>
                    </tr>
                </thead>
                <tbody id="tableBody"></tbody>
            </table>
        </div>
    </div>
    <script>
        const d = [{"nombre":"ROMERO ZUÑIGA VIVIANA MARCELA","lec":52,"mat":90,"soc":74,"cie":61,"ing":59,"global":342,"nivel":{"n":"Sobresaliente","c":"sob"}},{"nombre":"ZULETA GUERRA ROANALDO ANDRES","lec":52,"mat":88,"soc":78,"cie":61,"ing":46,"global":339,"nivel":{"n":"Sobresaliente","c":"sob"}},{"nombre":"SALCEDO BEDOYA JHOAN ANDRES","lec":42,"mat":88,"soc":78,"cie":57,"ing":53,"global":326,"nivel":{"n":"Sobresaliente","c":"sob"}},{"nombre":"SANCHEZ CASTRO DAINER ANDRES","lec":42,"mat":84,"soc":72,"cie":59,"ing":39,"global":311,"nivel":{"n":"Sobresaliente","c":"sob"}},{"nombre":"ACOSTA FERIA MARIA ESTHER","lec":44,"mat":72,"soc":76,"cie":50,"ing":64,"global":304,"nivel":{"n":"Sobresaliente","c":"sob"}},{"nombre":"HOYOS VERGARA HAROLD IVAN","lec":49,"mat":80,"soc":56,"cie":53,"ing":70,"global":302,"nivel":{"n":"Sobresaliente","c":"sob"}},{"nombre":"FUENTES DIAZ ELICEO ELI","lec":52,"mat":78,"soc":58,"cie":53,"ing":44,"global":295,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"DURANGO ZABALA JHOANS SEBASTIAN","lec":54,"mat":78,"soc":52,"cie":52,"ing":57,"global":294,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"BALATAZAR VILLERO JAIRO MANUEL","lec":52,"mat":80,"soc":56,"cie":48,"ing":37,"global":287,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"CABADIA PARRA MARIANA DE JESUS ","lec":39,"mat":82,"soc":54,"cie":55,"ing":40,"global":281,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"BARON CEBALLOS ANA BELEN","lec":37,"mat":64,"soc":66,"cie":57,"ing":55,"global":280,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"OTERO URANGO DAVIER ESTEBAN","lec":42,"mat":72,"soc":64,"cie":50,"ing":40,"global":278,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"URZOLA MARTINEZ ALEXANDRA","lec":44,"mat":70,"soc":58,"cie":54,"ing":44,"global":277,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"ARIAS MANCO XIMENA","lec":42,"mat":80,"soc":58,"cie":49,"ing":35,"global":277,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"BARON LUCAS LUISA FERNANDA","lec":47,"mat":70,"soc":58,"cie":50,"ing":39,"global":275,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"JARAMILLO CASTILLO EILIN ","lec":35,"mat":80,"soc":52,"cie":47,"ing":44,"global":263,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"ARROYO CASTRO CAMILO ANDRES","lec":49,"mat":86,"soc":34,"cie":45,"ing":39,"global":262,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"VERGARA GANDIA ELIANA MARCELA","lec":47,"mat":64,"soc":56,"cie":43,"ing":48,"global":261,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"MORELO VILLERO MARIA ANGELICA","lec":44,"mat":66,"soc":58,"cie":43,"ing":40,"global":259,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"PROMEDIO GENERAL","lec":43,"mat":68,"soc":52,"cie":46,"ing":44,"global":258,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"PEREZ MESTRA JORGE ANDRES","lec":52,"mat":62,"soc":44,"cie":52,"ing":39,"global":257,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"SUAREZ ENSUNCJO SAMIR MANUEL","lec":39,"mat":68,"soc":56,"cie":47,"ing":40,"global":257,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"ARRIETA  VERGARA KAREN SOFIA","lec":54,"mat":68,"soc":34,"cie":48,"ing":46,"global":253,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"SIBAJA BEGAMBRE ARENEDIS ","lec":42,"mat":64,"soc":58,"cie":41,"ing":44,"global":253,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"ROJAS CORDERO ADRIANA LUCIA","lec":47,"mat":58,"soc":54,"cie":45,"ing":46,"global":253,"nivel":{"n":"Normal","c":"nor"}},{"nombre":"PEÑA TORDECILLA DAYANA MICHEL","lec":39,"mat":58,"soc":56,"cie":40,"ing":46,"global":240,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"RODRIGUEZ RODRIGUEZ YULISA","lec":35,"mat":64,"soc":52,"cie":40,"ing":44,"global":237,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"MANCHEGO LOZANO ISABELLA ","lec":42,"mat":60,"soc":52,"cie":37,"ing":39,"global":235,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"CASTILLO PEREZ KAREN DAYANA ","lec":44,"mat":60,"soc":42,"cie":40,"ing":48,"global":233,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"ZABALA SANCHEZ LUIS MARIO","lec":35,"mat":80,"soc":38,"cie":36,"ing":28,"global":229,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"CASTRO MONTALVO JANER","lec":32,"mat":64,"soc":38,"cie":47,"ing":42,"global":224,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"MURILLO GOMEZ YULEIMIS ","lec":49,"mat":52,"soc":42,"cie":40,"ing":31,"global":223,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"CORREA HERNANDEZ JUAN DAVID","lec":35,"mat":60,"soc":48,"cie":31,"ing":48,"global":219,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"ZABALA MONTIEL DANIEL ANDRES ","lec":44,"mat":64,"soc":32,"cie":36,"ing":37,"global":217,"nivel":{"n":"Bajo","c":"baj"}},{"nombre":"GIL HOYOS LIZ VALERIA","lec":32,"mat":36,"soc":28,"cie":62,"ing":44,"global":199,"nivel":{"n":"Crítico","c":"cri"}},{"nombre":"JULIO ROMERO ALEXANDRA","lec":42,"mat":58,"soc":32,"cie":28,"ing":33,"global":197,"nivel":{"n":"Crítico","c":"cri"}},{"nombre":"CRUZ CASTRILLON GABRIEL ANTONIO","lec":35,"mat":38,"soc":26,"cie":25,"ing":28,"global":153,"nivel":{"n":"Crítico","c":"cri"}},{"nombre":"CERPA PEINADO NICOL TATIANA","lec":32,"mat":40,"soc":18,"cie":23,"ing":48,"global":148,"nivel":{"n":"Crítico","c":"cri"}}];
        // Render Tabla
        document.getElementById('tableBody').innerHTML = d.map((s,i)=>`
            <tr>
                <td>#${i+1}</td><td style="text-align:left; font-weight:600;">${s.nombre}</td>
                <td>${s.lec}</td><td>${s.mat}</td><td>${s.soc}</td><td>${s.cie}</td><td>${s.ing}</td>
                <td style="font-weight:800; color:#3d5afe">${s.global}</td>
                <td><span class="badge ${s.nivel.c}">${s.nivel.n}</span></td>
            </tr>`).join('');

        // Render Stats
        const mtr = [{k:'lec', l:'Lectura'}, {k:'mat', l:'Mates'}, {k:'soc', l:'Sociales'}, {k:'cie', l:'Ciencias'}, {k:'ing', l:'Inglés'}, {k:'global', l:'Global'}];
        document.getElementById('statsGrid').innerHTML = mtr.map(m => {
            const vs = d.map(x => Number(x[m.k]));
            const av = vs.reduce((a,b)=>a+b, 0) / vs.length;
            const avR = Math.round(av);
            const dsR = Math.round(Math.sqrt(vs.map(x => Math.pow(x - av, 2)).reduce((a, b) => a + b, 0) / vs.length));
            return `<div class="stat-card"><h5>${m.l}</h5><div class="val">${avR}</div><div class="desv">σ: ${dsR}</div></div>`;
        }).join('');

        // Render Charts
        const lv = { sob:0, nor:0, baj:0, cri:0 }; d.forEach(s => lv[s.nivel.c]++);
        new Chart(document.getElementById('pieChart'), { type: 'doughnut', data: { labels: ['Sob','Nor','Baj','Cri'], datasets: [{ data: Object.values(lv), backgroundColor: ['#10b981','#f59e0b','#f97316','#ef4444'] }] }, options:{maintainAspectRatio:false} });
        
        const avs = ['lec','mat','soc','cie','ing'].map(k => Math.round(d.reduce((a,b)=>a+b[k],0)/d.length));
        new Chart(document.getElementById('barChart'), { 
            type: 'bar', 
            data: { labels: ['Lectura','Matemáticas','Sociales','Ciencias','Inglés'], datasets: [{ data: avs, backgroundColor: ['#FF6384', '#36A2EB', '#FFCE56', '#4BC0C0', '#9966FF'], borderRadius: 10 }] },
            options: { maintainAspectRatio: false, plugins: { legend: { display: false } }, scales: { y: { beginAtZero: true, max: 100 } } }
        });
    </script>
</body>
</html>

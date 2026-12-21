# ARA 2695 — Mountaineer · Usage Guide / Guia de Uso / Guía de Uso

Theme: Climates. Local-first, trilingual (EN/PT/ES) earth & climate agent.

## English

### What this agent does
ARA 2695 is the Mountaineer of the 26xx family. It reads a mountain profile — altitude, exposure, season, wind and precipitation — and classifies the summit climate you are likely to meet, so a climb can be planned around weather rather than against it. Everything runs locally in `index.html`: no account, no tracking, no network calls for the core classification.

### Quick start
1. Open the published page, or clone the repository and open `index.html`.
2. Choose EN, PT or ES in the language switcher; the whole interface, including results and warnings, follows your choice.
3. Enter the summit altitude (metres), the face you will climb, the season, expected wind and whether precipitation is forecast.
4. Read the classification card: climate band, temperature lapse estimate, wind-chill note and a plain-language risk summary.
5. Copy or export the summary for your route plan; it stays on your device unless you share it.

### Reading the result
- **Climate band** maps altitude and latitude to a Köppen-style label.
- **Lapse rate** uses roughly 6.5 °C per 1,000 m as a planning baseline; inversions and foehn winds can break it, and the card says so.
- **Exposure** matters: a shaded face holds ice longer than a sunny one at the same altitude.
- Treat the output as a planning aid, never as a forecast. Always check an official mountain forecast and avalanche bulletin before leaving.

### Local-first data
Inputs and history are kept in your browser only. Clearing site data removes them. There is no sync and no server copy to delete.

### Troubleshooting
- Blank page: enable JavaScript and reload; the agent is a single file.
- Odd classification: re-check units (metres, not feet) and season.
- Language stuck: switch language once more; the choice is persisted.

## Português

### O que este agente faz
O ARA 2695 é o Montanhista da família 26xx. Ele lê um perfil de montanha — altitude, exposição, estação, vento e precipitação — e classifica o clima provável do cume, para planejar a subida a favor do tempo, e não contra ele. Tudo roda localmente em `index.html`: sem conta, sem rastreamento e sem chamadas de rede na classificação.

### Início rápido
1. Abra a página publicada ou clone o repositório e abra `index.html`.
2. Escolha EN, PT ou ES; toda a interface, incluindo resultados e avisos, acompanha a sua escolha.
3. Informe a altitude do cume (metros), a face da subida, a estação, o vento esperado e se há previsão de precipitação.
4. Leia o cartão de classificação: faixa climática, estimativa de queda de temperatura, sensação térmica do vento e resumo de riscos.
5. Copie ou exporte o resumo para o seu plano de rota; ele fica no seu dispositivo, salvo se você o compartilhar.

### Como ler o resultado
- **Faixa climática** relaciona altitude e latitude a um rótulo estilo Köppen.
- **Gradiente térmico** usa cerca de 6,5 °C por 1.000 m como base de planejamento; inversões e ventos foehn podem quebrá-lo, e o cartão avisa.
- **Exposição** importa: uma face sombreada segura gelo por mais tempo que uma face ensolarada na mesma altitude.
- Trate a saída como apoio ao planejamento, nunca como previsão. Consulte sempre a previsão oficial e o boletim de avalanches.

### Dados locais
Entradas e histórico ficam só no seu navegador. Limpar os dados do site os remove. Não há sincronização nem cópia em servidor.

### Problemas comuns
- Página em branco: ative o JavaScript e recarregue; é um arquivo único.
- Classificação estranha: confira as unidades (metros, não pés) e a estação.
- Idioma travado: troque o idioma mais uma vez; a escolha é salva.

## Español

### Qué hace este agente
ARA 2695 es el Montañero de la familia 26xx. Lee un perfil de montaña — altitud, exposición, estación, viento y precipitación — y clasifica el clima probable de la cumbre, para planificar la ascensión a favor del tiempo y no en su contra. Todo funciona localmente en `index.html`: sin cuenta, sin rastreo y sin llamadas de red.

### Inicio rápido
1. Abre la página publicada o clona el repositorio y abre `index.html`.
2. Elige EN, PT o ES; toda la interfaz, incluidos resultados y avisos, sigue tu elección.
3. Introduce la altitud de la cumbre (metros), la cara de ascenso, la estación, el viento esperado y si se prevé precipitación.
4. Lee la tarjeta de clasificación: franja climática, estimación de descenso térmico, sensación por viento y resumen de riesgos.
5. Copia o exporta el resumen para tu plan de ruta; permanece en tu dispositivo salvo que lo compartas.

### Cómo leer el resultado
- **Franja climática** relaciona altitud y latitud con una etiqueta tipo Köppen.
- **Gradiente térmico** usa unos 6,5 °C por 1.000 m como base; las inversiones y el viento foehn pueden romperlo, y la tarjeta lo indica.
- **Exposición**: una cara sombreada conserva el hielo más tiempo que una soleada a la misma altitud.
- Trata el resultado como ayuda de planificación, nunca como pronóstico. Consulta siempre el pronóstico oficial y el boletín de avalanchas.

### Datos locales
Las entradas y el historial quedan solo en tu navegador. Borrar los datos del sitio los elimina. No hay sincronización ni copia en servidor.

### Problemas frecuentes
- Página en blanco: activa JavaScript y recarga; es un solo archivo.
- Clasificación extraña: revisa las unidades (metros, no pies) y la estación.
- Idioma bloqueado: cambia el idioma una vez más; la elección se guarda.

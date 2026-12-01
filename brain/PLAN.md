# Plan · neuromitosis brain

Todo número es **estimado** hasta medirlo. Cada etapa deja un recibo (SHA-256 de datos, código y resultado).

## N0 · Corpus del Instituto
- Textos propios en español: clases del Diplomado, materiales de Teología, actas, preguntas de alumnos.
- Solo material con derechos del Instituto o licencia libre. Nada de datos personales de alumnos.
- Se divide en: calibración, adaptación y examen (el examen nunca se usa para entrenar).

## N1 · Observar (Kaggle, T4 x2)
- Notebook del paso 1 en `LutheranInstitute/tinyinkling/kaggle/`: frecuencia de cada experto por capa.
- Resultado: `hot_experts.csv` y la curva de cobertura (qué % de elecciones cubren 8, 16, 32, 64 expertos por capa).

## N2 · Dividir
- Podar expertos poco usados y reajustar el router a los que quedan.
- Probar varios cortes (por ejemplo 64, 32 y 16 expertos por capa) y medir la pérdida de cada uno.
- Riesgo: cargar los pesos completos para podar puede no caber en 29 GB de RAM de Kaggle (por medir).

## N3 · Adaptar
- Recuperar lo perdido con texto del Instituto (LoRA o ajuste solo de expertos).
- En T4 no hay bf16 nativo; viabilidad por medir. Si no cabe gratis, se detiene y Yæl decide.

## N4 · Medir y decidir
- Examen en español: hija contra madre (exactitud, fluidez, velocidad en la Victus).
- Si la hija pierde demasiado, se documenta y no se publica.

## N5 · Cerebro de asimovagent
- Servir la red con el motor de tinyINKLING en 127.0.0.1, detrás del túnel.
- El crate `providers` la llama como endpoint OpenAI-compatible; `trustclaw` la usa como su 🧠.
- Hermes (fork) la llama; Asimov la encarna. Cada respuesta con recibo `ae.receipt`.

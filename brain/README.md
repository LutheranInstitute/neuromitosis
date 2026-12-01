# neuromitosis · brain

**Nuestra red neuronal, nacida de dividir a Inkling.** El cerebro de neuromitosis y de asimovagent. Casa: neuromitosis.com. Laboratorio del Instituto Luterano Latinoamericano · #opensourceware.

> Estado: **batalla presente, nada medido todavía.** Todo tamaño o velocidad aquí es estimado hasta medirlo.
> Evidence ≠ Authority: las mediciones informan, Yæl decide.

## La idea

En la mitosis una célula se divide y la hija hereda lo esencial. neuromitosis hace lo mismo con Inkling-2-Mini (Thinking Machines Lab, MoE de 128 expertos por capa, 8 elegidos por token):

1. **Observar:** qué expertos elige el router cuando habla el español del Instituto.
2. **Dividir:** quedarnos con esos expertos y quitar los que casi nunca se usan.
3. **Adaptar:** enseñarle a la red hija lo que pierde al dividirse, con texto del Instituto.
4. **Medir:** la hija contra la madre en un examen en español. Si pierde demasiado, no se publica.

No entrenamos desde cero: con $0 de cómputo eso daría una red demasiado débil para ser un cerebro.

## asimovagent

| Parte | Qué es | Dónde |
|---|---|---|
| Cuerpo | Asimov (Menlo Research Asimov 1), `hermes-ae` | LutheranInstitute/hermes-ae |
| Manos | Hermes agent (fork) | LutheranInstitute/hermes-agent |
| Motor | Inkling corriendo en una laptop RTX de 6 GB | LutheranInstitute/tinyinkling |
| Sistema nervioso | neuromitosis (motor Rust: grafo, ejecutor, .disc) | este repo |
| **Cerebro** | **la red de neuromitosis** | **`brain/`** · se conecta por el crate `providers` y da personalidad a `trustclaw` |

## Plan

Ver [`PLAN.md`](PLAN.md).

## Reglas

- $0: cómputo propio y la cuota gratis de Kaggle. Nada de GPU rentada sin aprobación.
- Licencia del modelo madre revisada en su tarjeta antes de publicar cualquier peso derivado.
- Pesos: solo se publican si Yæl lo aprueba con las mediciones en la mano.
- Para alumnos: material libre, nada que vender.
- Código MIT (LICENSE del repo) · esta documentación CC BY 4.0.

---

*English:* neuromitosis is the Institute lab's own neural network, derived by "dividing" Inkling-2-Mini: keep the experts the Institute's Spanish actually routes to, prune the rest, adapt, and measure the child against the parent. It is the brain of asimovagent (Asimov body, Hermes agent hands, tinyINKLING engine). Nothing is measured yet.

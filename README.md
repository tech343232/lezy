# LEZY — De la oferta a los guiones de testeo

**LEZY** es una *skill* para Claude que toma los recursos de una oferta (página de ventas, PDFs, capturas, transcripciones de anuncios) y los convierte en **guiones de anuncios de testeo para Meta (Facebook / Instagram)**, listos para grabar.

Está pensada para productos digitales *low ticket* (aprox. $3–$17) y entrega todo en **español latino**, con lectura fluida.

---

## ¿Qué hace?

LEZY trabaja en **tres pasos, en orden**, porque cada uno alimenta al siguiente:

### 1. Entender al avatar
Lee todo el material de la oferta y extrae, **sin inventar**, lo que dice el público, en primera persona y clasificado en:

- 🎯 **Resultados deseados** — lo que quiere lograr.
- 🧱 **Obstáculos** — lo que hoy se lo impide.
- 🔁 **Intentos fallidos** — lo que ya probó y no le funcionó.

Si el material viene en portugués, inglés u otro idioma, lo traduce con fluidez (no palabra por palabra).

### 2. Estructura invisible de los anuncios
Pide los guiones de los anuncios que ya funcionan y, por cada uno:

1. Limpia marcas de tiempo y ruido.
2. Traduce al español latino.
3. Separa en **HOOK** (~3 s) · **BODY** (~40 s) · **CTA**.
4. Divide en micro párrafos y escribe encima la **intención** de cada uno.
5. Saca un **esqueleto reutilizable** (la secuencia de intenciones) y marca los patrones que se repiten entre anuncios.

### 3. Guiones de testeo nuevos
Con el avatar y el esqueleto redacta **5 guiones nuevos** (o los que pidas), cada uno con:

- Un **ángulo distinto** (no cinco versiones de lo mismo).
- Hook construido con la fórmula **Ángulo + Beneficio**.
- **3 hooks alternativos** para testear con el mismo cuerpo.
- CTA claro y coherente con el destino (página, WhatsApp, etc.).

---

## El "cerebro" de LEZY

La skill incluye conocimiento de copy de respuesta directa que usa al redactar:

- **Ángulos de hook:** novedad, pregunta paradójica, historia personal, curiosidad, contrario, conspiración, prueba social, antes y después, el gran error, etc.
- **Tipos de beneficio:** funcional, dimensional, emocional; explícito vs. implícito.
- **De necesidad a deseo:** cómo un deseo de masa se abre en deseos secundarios = nuevas "fatias" de público para testear.
- **Hooks potentes:** mecanismo mágico, terror bajo tu nariz, "¡lo sabía!", indignación, secreto antiguo, nueva ciencia, el gurú desconocido, "como tú, pero peor".
- **Buenas prácticas de CTA** y **patrones de copy** para low ticket (bullets de curiosidad, enemigo común, oferta apilada, escasez creíble, inversión del riesgo…).

---

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| [`lezy/SKILL.md`](lezy/SKILL.md) | Las instrucciones completas de la skill (legible en GitHub). |
| [`lezy.skill`](lezy.skill) | La skill empaquetada, lista para instalar. |

## Cómo instalarla

**En Claude (claude.ai / app de escritorio):**
1. Descarga [`lezy.skill`](lezy.skill).
2. Ve a **Configuración → Capacidades → Skills** y súbela.

**En Claude Code:**
Copia la carpeta `lezy/` dentro de `~/.claude/skills/` (o en `.claude/skills/` de tu proyecto).

## Cómo usarla

Escríbele a Claude algo como:

> "LEZY, modela los anuncios de esta oferta" — y adjunta la página de ventas, capturas, PDFs y las transcripciones de los anuncios.

LEZY te dirá en qué paso está y qué necesita en cada momento.

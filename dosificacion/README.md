# ALIGRI · Calculadora de dosificación

Aplicación web estática en `dosificacion/index.html`. No necesita servidor, base de datos ni instalación.

## Tabla de referencia
Documento TB-CM-001, versión 3, marzo de 2024.

| Proceso | Sustancia | Base |
| --- | --- | --- |
| Plátano verde pelado | Ácido cítrico | 100 g por 900 kg |
| Yuca pelada | Oxiless | 100 g por 500 kg |
| Maduración de plátano | Ethrel | 30 mL por 5.000 kg |

## Publicar sin modificar la web existente
1. Abrir **Settings → Pages** de este repositorio.
2. En **Build and deployment**, seleccionar **Deploy from a branch**.
3. Elegir **main** y **/(root)**, guardar.
4. Abrir: https://infofoodnexus.github.io/vacante-aligri/dosificacion/

La publicación requiere permisos de administración del repositorio. El QR que se genere debe usar esta misma URL. El archivo raíz `/index.html` de la vacante no se modifica.

## Alcances y precauciones técnicas
- Los mg/kg mostrados para ácido cítrico y Oxiless son valores **nominales de masa añadida**. No son resultados analíticos residuales.
- La mezcla comercial Oxiless requiere composición confirmada y análisis de SO₂ residual de la yuca. La categoría Codex GSFA 04.2.1.3 incluye una referencia de 50 mg/kg como SO₂ residual para determinadas hortalizas frescas peladas, bajo condiciones de uso. Su aplicabilidad legal y técnica debe validarse.
- La Resolución 5109 de 2005 contempla declaración de sulfitos a partir de 10 mg/kg en el marco del rotulado aplicable.
- Ethrel: el cálculo reproduce la hoja interna, pero **no verifica autorización ICA para uso en plátano**; no debe interpretarse como instrucción de aplicación ni aprobación regulatoria. La equivalencia de etefón activo presupone exclusivamente Ethrel 48 SL a 480 g/L.
- Revisar los documentos de formulación y método validado antes de utilizar la herramienta en producción.

Fuentes: [Resolución 4124/1991](https://normograma.invima.gov.co/compilacion/docs/resolucion_minsalud_4124_1991.htm), [Resolución 4125/1991](https://normograma.invima.gov.co/compilacion/docs/resolucion_minsalud_r4125_91.htm), [Codex categoría 04.2.1.3](https://codex.fao.org/es/codex-texts/codex-online-databases/gsfa/food-additives-categories/food-category-details?categoryId=0073ded6-249a-f111-b8dc-70a8a5613865), [Resolución 5109/2005](https://normograma.invima.gov.co/compilacion/docs/resolucion_minproteccion_5109_2005.htm), [Bayer Ethrel SL48](https://www.agro.bayer.co/es-co/productos/product-details.html/growth%20regulators/ethrel_sl48.html).

# Pendientes antes de enviar a JOGO

Estado: el paper está en la plantilla de Springer (`main.tex`, 27 páginas) y la carta de presentación es `cover_letter.tex`. Ya se aplicaron los comentarios de la revisión interna. Lo que falta:

## Hecho
- Lectura completa del PDF.
- Páginas de Yamamura y Tanaka (BIT 42(1):214--230, 2002) y de Ninin (LNCS 9582:555--559, 2016).
- Decisiones: se mantiene el nombre «self-certifying»; las cifras de «What did not pay» quedan con la advertencia; no se corre el experimento de control del sesgo del banco; la declaración de uso de IA queda como está.

## Necesario
1. **Nueva versión en Zenodo** (sobre el DOI 10.5281/zenodo.24284785). Debe incluir:
   - un tag de este repositorio (`rilianx/ibex-sc`), con el paper, `experiments/` y el plugin;
   - el fork de investigación (rama `dfb-sc-paper` de `rilianx/ibex-lib`), como en la versión anterior.

   Después, actualizar el DOI si cambia en `main.tex` (sección *Data, materials and code availability*), `README.md`, `paper/README.md`, `experiments/README.md` y la carta.
2. **Revisores sugeridos** (opcional en JOGO): completar el comentario al final de `cover_letter.tex` o borrarlo.
3. **Datos del envío en Editorial Manager:**
   - ORCID de los tres autores;
   - financiamiento (Fondecyt 1260159);
   - copiar el abstract en texto plano;
   - palabras clave;
   - códigos MSC (90C26, 65G40, 90C05, 65K05).
4. **Subir las fuentes:** `main.tex`, `refs.bib`, `sn-jnl.cls`, `sn-mathphys-num.bst`, `fig_*.dat` (la figura 2 se genera con pgfplots desde esos archivos) y el PDF.

## Menores
5. Regenerar `main-kindle.pdf` con `kindle.sh` si se quiere la versión para lector.
6. Borrar en GitHub las ramas ya fusionadas de este repositorio: `claude/paper-title-header-*` y `claude/readme-paper-revision-*`.
7. Revisar el estado del PR de la corrección a Ibex (ibex-team/ibex-lib#579), que el paper cita como «submitted upstream».

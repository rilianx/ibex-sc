# Pendientes antes de enviar a JOGO

Estado: el paper está en la plantilla de Springer (`main.tex`, 27 páginas) y la carta de presentación es `cover_letter.tex`. Ya se aplicaron los comentarios de la revisión interna. Lo que falta:

## Necesario
1. **Leer el PDF completo.** Hubo muchos cambios de redacción (abstract, intro, related work, §4, §5, conclusión). Revisar que se lea bien de corrido y que no haya repeticiones.
2. **Nueva versión en Zenodo** (sobre el DOI 10.5281/zenodo.24284785). Debe incluir:
   - un tag de este repositorio (`rilianx/ibex-sc`), con el paper, `experiments/` y el plugin;
   - el fork de investigación (rama `dfb-sc-paper` de `rilianx/ibex-lib`), como en la versión anterior.

   Después, actualizar el DOI si cambia en `main.tex` (sección *Data, materials and code availability*), `README.md`, `paper/README.md`, `experiments/README.md` y la carta.
3. **Referencias con datos incompletos** en `refs.bib`:
   - `yamamura2002dual` (Yamamura y Tanaka, BIT 42(1), 2002): faltan las páginas;
   - `ninin2016ibex` (LNCS 9582): faltan las páginas.
4. **Revisores sugeridos** (opcional en JOGO): completar el comentario al final de `cover_letter.tex` o borrarlo.
5. **Datos del envío en Editorial Manager:**
   - ORCID de los tres autores;
   - financiamiento (Fondecyt 1260159);
   - copiar el abstract en texto plano;
   - palabras clave;
   - códigos MSC (90C26, 65G40, 90C05, 65K05).
6. **Subir las fuentes:** `main.tex`, `refs.bib`, `sn-jnl.cls`, `sn-mathphys-num.bst`, `fig_*.dat` (la figura 2 se genera con pgfplots desde esos archivos) y el PDF.

## Para decidir
7. **Nombre «self-certifying»:** el revisor lo cuestionó; se mantuvo, con una aclaración en §4 («The name self-certifying refers to (iii)…»). Confirmar.
8. **Cifras de «What did not pay» (§6):** vienen de mediciones hechas durante el desarrollo, con versiones anteriores del código (`examples/dfb/ESTADO.md` del fork). El texto lo advierte. Decidir si basta o si se re-mide alguna.
9. **Sesgo del banco** (las cajas salen de búsquedas con SC): hoy solo se argumenta en el texto (§5.1). Opcionalmente, grabar un banco desde búsquedas con R0 en una muestra y mostrar que los cocientes no cambian.

## Menores
10. Regenerar `main-kindle.pdf` con `kindle.sh` si se quiere la versión para lector.
11. Borrar en GitHub las ramas ya fusionadas de este repositorio: `claude/paper-title-header-*` y `claude/readme-paper-revision-*`.
12. Revisar el estado del PR de la corrección a Ibex (ibex-team/ibex-lib#579), que el paper cita como «submitted upstream».
13. Revisar que la declaración de uso de IA generativa siga la política vigente de Springer.

# Guida Operativa BT2026: Compiti e Adempimenti del Comune (Ufficio SIT)

## 1. Quadro Generale e Autonomia Operativa
* **Natura dell'Aggiornamento**: Revisione intermedio-speditiva delle Basi Territoriali ISTAT (BT2026).
* **Ambito**: Esclusivamente **espansioni dell'edificato** e **accuratezza geometrica** dei confini. Le sezioni di censimento (SdC) consolidate senza variazioni **non vanno ridisegnate**.
* **Autonomia GC**: I Grandi Comuni (dotati di Aree Sub-Comunali - ASC) gestiscono in autonomia l'editing cartografico e la compilazione delle tabelle, per poi interfacciarsi con l'ISTAT per la validazione formale.

---

## 2. Attività Operative Principali

### A. Fotointerpretazione ed Editing dell'Edificato
* **Identificazione fabbricati esterni**: Esaminare i perimetri delle località BT2021 (Centri, Nuclei, Produttive) per individuare nuovi edifici.
* **Soglie di distanza (tetto-tetto)**:
  * **Centri Abitati**: 70 metri.
  * **Nuclei Abitati e Località Produttive**: 30 metri.
  * **Raddoppio delle distanze**: Fino a **140 m** (Centri) e **60 m** (Nuclei) se gli edifici sorgono lungo la medesima arteria stradale principale o in presenza di dislivelli del terreno.
* **Tracciamento dei confini**: Il perimetro della sezione deve scorrere lungo la mezzeria di elementi fisici evidenti (strade, corsi d'acqua).

### B. Gestione e Codifica delle Sezioni di Censimento (SdC)
* **Regola dei 7 Edifici**:
  * **≥ 7 edifici** (o **≥ 5 ettari** per aree produttive): Creazione di una **NUOVA Sezione di Censimento**.
  * **< 7 edifici**: Ampliamento della sezione preesistente valorizzando **`MODIFICA = 1`**.
* **Codifica Nuove Sezioni**: Codice univoco a 7 cifre che **inizia obbligatoriamente per '9'** (es. `9000001`).
* **Integrità Territoriale**: Ogni sezione deve appartenere a **una sola località**.
* **Uso del Suolo (`COD_TIPO_S`)**: Attribuzione del codice tipologico per qualificare l'uso prevalente del suolo (es. `1` per Residenziale, `12` per Produttivo, `26` per Agricolo, `29` per Casa comunale).

### C. Perimetrazione Nuove Località in Case Sparse (`TIPO_LOC = 4`)
* **Criteri di individuazione**:
  * Raggruppamento di **almeno 15 edifici** (distanza reciproca ≤ 30 m) isolati dalle altre località.
  * Insediamenti commerciali/industriali con estensione **≥ 5 ettari**.
* **Codifica**:
  * Nel layer geografico `SEZ26_PPPCCC`: Assegnare `TIPO_LOC` (1=Centro, 2=Nucleo, 3=Produttiva) e codice `LOC` progressivo da **`50001`** in poi.
  * Nella tabella `LOC26_PPPCCC`: Inserire la nuova località con codice, denominazione e altitudine.

### D. Correzione dell'Accuratezza Geometrica
* **Rettifica confini che tagliano edifici**: Ridisegnare la sezione per includere l'edificio interamente in una sola SdC.
* **Campo `MODIFICA`**:
  * **`MODIFICA = 2`**: Aggiustamenti geometrici puri (senza inclusione di fabbricati).
  * **`MODIFICA = 1`**: Aggiustamento geometrico con inclusione simultanea di < 7 edifici.

### E. Limiti Invalicabili e Deroga Speciale
* **Limiti Invalicabili**: Confini comunali, Aree Sub-Comunali (ASC), Isole Amministrative (ISAM) e Zone in Contestazione (ZIC).
* **Deroga dei 7 edifici**: Se un'espansione dell'edificato avviene a cavallo di un limite invalicabile, **si DEVE tracciare una nuova sezione per ciascuna porzione, ANCHE IN DEROGA alla regola dei 7 edifici** (ossia anche per 1 solo edificio).

---

## 3. Checklist e Tracciati di Output per l'Invio ISTAT
1. **Layer Vettoriale (Shapefile)**: `SEZ26_PPPCCC.shp` (e relativi file `.dbf`, `.shx`, `.prj`).
2. **Tabelle Anagrafiche Associate (CSV/DBF)**:
   * `LOC26_PPPCCC.csv` (anagrafica località).
   * `ASC26_PPPCCC.csv` (aree sub-comunali).
   * `ISAM26_PPPCCC.csv` (isole amministrative).
   * `ZIC26_PPPCCC.csv` (zone in contestazione).
3. **Validazione Topologica Finale**: Assenza totale di gap (buchi) o overlaps (sovrapposizioni) e copertura 100% del territorio comunale.

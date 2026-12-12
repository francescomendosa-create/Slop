# Slop

App **autonoma** (PWA) per calcolare le tonnellate movimentate sui serbatoi:

- TK10000  
- TK10604  
- TK10605  
- TK10606A  
- TK10606B  

I coefficienti sono una **copia locale** di quelli usati in ServiceHub. ServiceHub non viene modificato.

## Uso

1. Inserisci livello iniziale + orario e livello finale + orario (mm).
2. Ottieni il delta in tonnellate.

Formula: `Δt = |fin − ini| / 1000 × coeff` (coeff in t/m).

## Installazione icona

Dal browser: *Aggiungi a schermata Home* / *Installa app*.

## Sviluppo locale

```powershell
npx --yes serve .
```

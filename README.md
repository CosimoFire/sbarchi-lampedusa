# Sbarchi dopo Lampedusa – dataviz Radar QN

Pagine statiche (D3 v7) nello stile Radar. I dati sono CSV in `data/` (separatore `;`, virgola decimale).

| Cartella | Contenuto | Fonte |
|---|---|---|
| `sbarchi-annuali` | Sbarchi in Italia 2014–2026 | Viminale, cruscotto 18/12/2026 |
| `sbarchi-mensili` | Sbarchi per mese 2024–2026 | Viminale |
| `sbarchi-nazionalita` | Nazionalità degli sbarcati 2026 | Viminale |
| `mappa-rotte-frontex` | Mappa schematica delle sei rotte Frontex, partenze e arrivi | Frontex (EUROSUR, 2/12/2026) |
| `morti-per-rotta` | Morti e dispersi per anno e rotta | IOM Missing Migrants Project |
| `sbarchi-paese-imbarco` | Sbarcati in Italia per paese di imbarco, 2017-2026 | UNHCR su dati Ministero dell'Interno |
| `sbarchi-paese-imbarco-quote` | Quota degli sbarcati per paese di imbarco, 2017-2026 | UNHCR su dati Ministero dell'Interno |
| `morti-per-mille` | Morti e dispersi ogni 1.000 arrivati, Mediterraneo centrale | IOM MMP + IOM DTM Europe |
| `globo-provenienze` | Globo: nazionalità dei migranti in Libia, Tunisia, Algeria | IOM DTM (via Libya Herald), UNHCR, Alarme Phone Sahara, MMC |
| `mappa-morti-iom` | Mappa degli incidenti (celle di 1°) | IOM MMP |
| `confronto-rotte` | Rotte Frontex e rotte IOM: differenze | Frontex, IOM |

## Note sui dati
- `iom-mappa-celle.csv`: coordinate IOM arrotondate a 1° e sommate; celle sotto i 15 morti e dispersi escluse (42.562 su 43.545).
- `iom-morti-su-arrivi-med-centrale.csv`: arrivi = sbarchi via mare in Italia + Malta (DTM Europe); 2026 al 15 dicembre. Spagna, Grecia (2019) e Cipro non sono stati scaricati, quindi il rapporto è solo per il Mediterraneo centrale.
- `frontex-rotte-annuali.csv`: somma delle rilevazioni mensili per rotta; 2026 fino a ottobre.
- Il Viminale non pubblica gli sbarchi per porto o comune; il Missing Migrants Project parte dal 2014 (il naufragio di Lampedusa del 3 ottobre 2013 è escluso).

# Testo – Le rotte nel tempo e i punti di partenza

Le cifre sono ricalcolate dai file in `data/`. Le note tra parentesi quadre sono per la redazione e non vanno pubblicate.

---

## Titolo
**Le rotte cambiano ogni anno: dalla Libia alla Tunisia e ritorno, con l'Algeria che cresce**

## Testo

Quando si parla di rotte si mescolano tre cose diverse. Frontex, l'agenzia europea delle frontiere, conta gli attraversamenti irregolari rilevati alle frontiere esterne dell'Ue e li assegna a una rotta in base al confine attraversato: il Mediterraneo centrale è il tratto verso Italia e Malta. L'IOM, l'agenzia dell'Onu per le migrazioni, assegna a ogni incidente mortale la rotta del viaggio. L'UNHCR, l'agenzia dell'Onu per i rifugiati, dice invece da quale paese sono partite le persone sbarcate in Italia. Solo l'ultima risponde alla domanda «da dove si parte», e lo fa solo per chi è arrivato in Italia: restano fuori gli intercettati e riportati indietro e chi è diretto altrove.

**Il Mediterraneo centrale nel tempo.** Secondo Frontex gli attraversamenti verso Italia e Malta toccano i 170 mila nel 2014 e il massimo nel 2016, con 181 mila. Poi il crollo: 23 mila nel 2018 e 14 mila nel 2019, il minimo della serie. Dal 2020 la risalita, fino a 158 mila nel 2023, e poi la discesa a 67 mila sia nel 2024 sia nel 2025. Il peso sul totale europeo oscilla molto, perché dipende dalle altre rotte: dal 58% del 2017 al 16% del 2018, quando Spagna e Grecia superano ciascuna i 56 mila attraversamenti, al 41% del 2023 e al 37% del 2025.

**Da dove si parte: Libia, Tunisia, e di nuovo Libia.** Nel 2017 il 91% di chi sbarcava in Italia era partito dalla Libia (108.409 persone su 119.369). L'anno dopo la quota scende al 56% e nel 2019 al 36%. La Tunisia sale: 25% nel 2018, 32% nel 2019 e nel 2020 la supera, con il 43% contro il 38%. Nel 2021 e nel 2022 la Libia torna prima (47% e 51%), mentre la Turchia pesa il 19% e il 15%. Il 2023 è l'anno della Tunisia: 97.667 persone, il 62% degli sbarcati, contro il 33% della Libia. Poi la Tunisia crolla: 29% nel 2024 e 7% nel 2025, quando la Libia risale all'88%. Nel 2026, al 13 dicembre, la Libia è al 77%, la Tunisia al 9% e l'Algeria, che nel 2025 era al 3%, al 13%: sono 3.917 arrivi, più del doppio dei 1.798 del 2025.

**I punti di partenza.** I cruscotti UNHCR indicano anche i luoghi, anno per anno:

- **Libia.** Nel 2018 i punti principali sono Zuwara, Garabulli e Al Khums; nel 2020 nove su dieci partono da Zuwara, Zawiya e Sabratha. Nel 2025 il rapporto congiunto IOM-UNHCR colloca le partenze quasi tutte nella Libia occidentale (Zuwara, Sabratha, Sorman, Azzawiya), e solo il 3% circa dalla Cirenaica. Nel 2023 un terzo di chi partiva dalla Libia era invece partito da Bengasi e Tobruk.
- **Tunisia.** Zarzis, Sfax e le isole Kerkennah nel 2018; Sfax, Zarzis, Mahdia, Sidi Mansour e Djerba nel 2020. Nel 2025, secondo il rapporto, le partenze dei non tunisini restano concentrate nel governatorato di Sfax, con qualche spostamento verso nord, nell'area di Mahdia. [fonte del dato sull'area di Mahdia: GI-TOC, citata dal rapporto]
- **Algeria.** Annaba è il punto più usato nel 2018; gli sbarchi arrivano soprattutto in Sardegna. In ottobre 2026, secondo l'UNHCR, l'Algeria pesa per il 18% degli arrivi e il 18% degli sbarchi è in Sardegna.
- **Turchia.** Antalya e Smirne (Izmir): le barche a vela verso Calabria e Puglia, con afghani, iraniani e iracheni.

**Le altre rotte.** Il quadro europeo, secondo Frontex, è più mosso. Il Mediterraneo orientale, verso la Grecia, ha il picco nel 2015, con quasi 885 mila attraversamenti, e poi risale fino a 70 mila nel 2024 e a 53 mila nel 2025. I Balcani occidentali toccano 764 mila nel 2015 e di nuovo 144 mila nel 2022, per scendere a 13 mila nel 2025. Il Mediterraneo occidentale, verso la Spagna, ha il massimo nel 2018 con 56 mila. La rotta africana occidentale, quella delle Canarie, passa da 24 mila nel 2020 a 47 mila nel 2024 e scende a 18 mila nel 2025. I dati 2026 di Frontex arrivano a ottobre, quindi non si confrontano con gli anni interi.

**Cosa non dicono i dati.** Le serie sono provvisorie e non coprono le stesse cose. Frontex conta eventi di attraversamento, non persone, e non conta i morti. L'IOM conta morti e dispersi per rotta, ma non il luogo di partenza. L'UNHCR conta gli arrivati in Italia, non i tentativi falliti. Per il 2017 il cruscotto UNHCR distingue solo la Libia. Quando una quota cambia da un anno all'altro, i dati dicono quanto, non perché.

---

## Cosa è verificato e cosa no
- Serie Frontex per rotta: `frontex-rotte-annuali.csv` (somma delle rilevazioni mensili; 2026 fino a ottobre). Mediterraneo centrale: 170.664 (2014), 181.376 (2016), 23.485 (2018), 14.003 (2019), 158.026 (2023), 66.855 (2024), 66.551 (2025). Quote sul totale europeo ricalcolate: 58% (2017), 16% (2018), 41% (2023), 37% (2025).
- Paesi di imbarco 2017-2026: `unhcr-paese-imbarco.csv` (cruscotti UNHCR di dicembre di ogni anno, overview UNHCR 2025, aggiornamento settimanale al 13/12/2026). Ogni anno la somma dei paesi coincide con il totale del Viminale. Quote ricalcolate dalle cifre.
- Punti di partenza: testo dei cruscotti UNHCR 2018 (Libia: Zuwara, Garabulli, Al Khums; Tunisia: Zarzis, Sfax, Kerkennah; Algeria: Annaba; Turchia: Antalya, Izmir), 2020 (Libia: Zuwara, Zawiya, Sabratha; Tunisia: Sfax, Zarzis, Mahdia, Sidi Mansour, Djerba; Turchia: Izmir) e del rapporto congiunto IOM-UNHCR 2025 (Libia occidentale: Zuwara, Sabratha, Sorman, Azzawiya; Tunisia: Sfax, Mahdia). Il dato 2023 sulla Cirenaica (un terzo delle partenze dalla Libia) è dell'overview UNHCR 2025.
- Ottobre 2026: Algeria 18%, Sardegna 18% degli sbarchi (UNHCR, aggiornamento mensile).
- Non verificato: i luoghi di partenza per gli anni non citati qui (2017, 2019, 2021-2024), non letti nei cruscotti.
- Frontex: ho usato la classificazione degli «attraversamenti irregolari rilevati»; il nome delle rotte è quello dell'agenzia.

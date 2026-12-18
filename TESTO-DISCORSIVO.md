# Testo – Sbarchi dopo Lampedusa (versione discorsiva)

Poche cifre, tutte ricalcolate dai file in `data/`. Le note tra parentesi quadre sono per la redazione e non vanno pubblicate.

---

## Titolo
**Dopo Lampedusa: gli sbarchi si sono più che dimezzati, ma la rotta resta la più letale**

## Testo

Quando il 3 ottobre 2013 un barcone si rovesciò davanti a Lampedusa [dato esterno ai dataset: verificare numero delle vittime con fonte ufficiale], gli sbarchi in Italia erano un fenomeno già grande, ma i numeri più alti dovevano ancora arrivare. Da quando il Viminale pubblica la serie, nel 2014, il massimo è del 2016, con oltre 181 mila persone sbarcate. Il minimo, nel 2019, è sotto le 12 mila. Poi una nuova risalita fino a 157 mila nel 2023 e una discesa: 66 mila sia nel 2024 sia nel 2025.

Il 2026 va ancora più in basso. Al 18 dicembre gli sbarchi sono circa 30 mila, più della metà in meno rispetto allo stesso periodo dell'anno scorso. Nessun mese del 2026 supera i 4 mila arrivi; nel 2025 il mese più affollato, settembre, ne aveva avuti più di 8 mila.

**Quando si parte.** Gli sbarchi seguono un andamento stagionale, ma meno netto di quanto si pensi. Nel 2024 e nel 2025 più della metà delle persone è arrivata tra giugno e ottobre (51,5% e 54,2%); nel 2026, finora, il 51,8%. I mesi più quieti sono quelli invernali, gennaio e febbraio, e dicembre. Ma non è una regola: nel 2024 marzo (6.857) fu più affollato di giugno; nel 2025 il picco è in autunno. Sono tre anni soli, e le serie mensili del Viminale non vanno più indietro nel cruscotto: servono più anni per parlare di una vera stagionalità. Un limite in più: il Viminale conta gli sbarchi, non le partenze. Le due date sono vicine, perché la traversata dura al massimo pochi giorni, ma non coincidono, e i dati non dicono perché si parta di più in un mese o nell'altro.

**Le rotte.** Per capire dove va il flusso verso l'Europa, Frontex conta gli attraversamenti irregolari alle frontiere esterne dell'Ue. Nel 2025 il Mediterraneo centrale, cioè i confini marittimi di Italia e Malta, pesa il 37% del totale; viene prima del Mediterraneo orientale, quello verso la Grecia e Cipro. Frontex, però, non conta le persone ma gli attraversamenti, e non conta i morti.

**I morti.** Per questo servono i dati dell'Organizzazione internazionale per le migrazioni (IOM). Dal 2014 il suo progetto Missing Migrants ha registrato circa 27 mila morti e dispersi sul Mediterraneo centrale, il 60% di tutte le vittime sulle rotte verso l'Europa classificate da IOM. Due su tre sono dispersi, non corpi ritrovati. Gran parte degli incidenti è collocata al largo della Libia (il 69%) e della Tunisia (il 16%).

**Quanto è pericolosa la traversata.** Mettendo i morti in rapporto agli arrivati, il quadro cambia. Nel 2019, quando gli sbarchi erano ai minimi, si contavano circa 85 morti e dispersi ogni mille arrivati; nel 2022, quando gli arrivi erano più di 100 mila, circa 13. Non è la probabilità di morire: tra i morti ci sono persone partite e mai arrivate, mentre gli arrivati non comprendono chi è stato intercettato e riportato indietro. È un rapporto tra quel che si conta da una parte e dall'altra.

**Da dove si parte.** I dati IOM sui morti non lo dicono: registrano dove avviene l'incidente, non da dove è partita la barca. Lo dicono invece gli aggiornamenti dell'UNHCR sull'Italia, costruiti sui dati del Viminale, che attribuiscono ogni sbarco al paese di imbarco. Attenzione a cosa sono: non le partenze totali, ma solo le persone arrivate in Italia via mare, classificate per paese da cui sono partite. Restano fuori chi è stato intercettato e riportato indietro e chi è diretto a Malta, in Grecia o in Spagna. Al 13 dicembre 2026 su 29.839 arrivi, 23.037 (il 77%) sono partiti dalla Libia, 3.917 (il 13%) dall'Algeria, 2.792 (il 9%) dalla Tunisia e 93 dalla Turchia. Un anno fa, nello stesso periodo, la Libia pesava per l'88% (57.182 su 64.882), la Tunisia per il 7% (4.675), l'Algeria per il 3% (1.798) e la Turchia per il 2% (1.216). Il calo degli sbarchi è quasi tutto un calo degli arrivi dalla Libia: 34 mila persone in meno su 35 mila. Quelli dall'Algeria, diretti soprattutto in Sardegna, sono più che raddoppiati.

La geografia delle partenze, del resto, cambia quasi ogni anno. Nel 2017 il 91% di chi sbarcava in Italia era partito dalla Libia (108.409 persone); l'anno dopo, con gli sbarchi crollati a 23 mila, la quota scese al 56% e nel 2019 al 36%, con la Tunisia al 32%. Nel 2020 la Tunisia superò la Libia (43% contro 38%), poi tornò dietro. Nel 2023 è la Tunisia a dominare: 97.667 persone, il 62% degli sbarcati, contro il 33% della Libia. Da lì la discesa: 29% nel 2024 e 7% nel 2025, mentre la Libia sale al 63% e poi all'88%. La Turchia pesa tra il 12% e il 19% dal 2018 al 2022 (19% nel 2021, 15% nel 2022), per poi scendere a 93 persone nel 2026.

Nel corso del 2026 il quadro cambia anche mese per mese. Secondo gli aggiornamenti mensili dell'UNHCR la Libia pesava per l'87% degli arrivi a marzo e per il 66% a luglio e a settembre; l'Algeria passa dal 5% di marzo al 26% di luglio, al 21% di settembre e al 18% di ottobre. In ottobre il 66% degli arrivi è sbarcato in Sicilia e il 18% in Sardegna. Sono quote sugli arrivi del mese, quindi dicono come si divide il flusso, non quante partenze ci siano state.

---

## Cosa è verificato e cosa no
- Sbarchi e nazionalità: Viminale, cruscotto del 18/12/2026 (`viminale-annuali.csv`, `viminale-mensili.csv`).
- Quote stagionali: giugno-ottobre sul totale annuo, ricalcolate da `viminale-mensili.csv` (2024: 34.300 su 66.617; 2025: 35.975 su 66.316; 2026: 15.178 su 29.313, gennaio-novembre).
- Frontex 2025: 66.551 su 179.921 rilevazioni (37,0%).
- IOM: 27.045 morti e dispersi sul Mediterraneo centrale dal 2014 al 15/12/2026, il 60,1% di 44.975; luogo dell'incidente: Libia 18.774 (69,4%), Tunisia 4.251 (15,7%), Italia 1.719, Grecia 986, Egitto 967, Malta 178, Algeria 170.
- Morti ogni mille arrivati: 84,8 nel 2019 e 13,4 nel 2022 (arrivi via mare Italia + Malta, IOM DTM Europe).
- Partenze per paese di imbarco: UNHCR, Italy weekly sea arrivals update, dati al 13/12/2026 (grafico letto sul PDF e verificato: la somma 23.037 + 3.917 + 2.792 + 93 dà il totale 29.839). Totale 2025 stesso periodo: 57.182 + 1.798 + 4.675 + 1.216 + 11 = 64.882. Quote mensili per paese di imbarco (marzo 87/8/5, luglio 66/26/7, settembre 66/21/13 per Libia/Algeria/Tunisia, ottobre 71/18/11) e sbarchi per regione in ottobre: UNHCR, Italy monthly sea arrivals update, marzo-ottobre 2026 (cumulati gennaio-settembre 2026 coerenti con ottobre: Libia 17.748, Algeria 2.963, Tunisia 2.087, Turchia 93). Il calo Libia 2026 rispetto al 2025: 57.182 meno 23.037 = 34.145 su un calo totale di 35.043. Gli arrivi di ottobre (3.917) coincidono con il Viminale.
- Serie storica per paese di imbarco 2017-2026 (`data/unhcr-paese-imbarco.csv`): cruscotti annuali UNHCR di dicembre di ciascun anno (2017: solo Libia 108.409; 2018-2024) e UNHCR Italy Sea Arrivals Overview 2025; 2026 al 13/12. Ogni anno la somma dei paesi coincide con il totale annuo del Viminale (verificato nello script). "Altri" = Grecia, Libano, Albania, Montenegro, Egitto, non classificati; 2017: tutti i paesi diversi dalla Libia. Le quote percentuali sono ricalcolate sulle cifre, non copiate dai PDF.
- Non verificato: il numero delle vittime del naufragio del 3 ottobre 2013 (non presente nei dataset).

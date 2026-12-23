# json_to_csv

Convertitore per il workflow Meraki "Security Assessment automation": trasforma l'output JSON
dell'attività **Build Report** in un CSV pronto per Excel.

## Uso

1. Scarica `index.html` e aprilo con un doppio clic (Edge, Chrome o Firefox).
2. In Cisco Workflows apri l'esecuzione, clicca su **Build Report** e copia tutto l'output.
3. Incollalo nella pagina, oppure trascina il file JSON: la conversione parte da sola.
4. Premi **Scarica CSV**.

L'anteprima si può filtrare per stato e per testo. Il CSV scaricato contiene sempre tutte le righe.

Per provarlo senza un report vero c'è `esempi/esempio.json`, con dati inventati.

## Riservatezza

La conversione avviene nel browser e la pagina non può aprire connessioni di rete.
Non caricare report reali in questo repository: contengono nomi di amministratori e vulnerabilità.

## Formato

Il JSON deve contenere un campo di testo che inizia con `stato;area;regola;` (di norma `csvText`).
Il CSV usa `;` come separatore e la codifica UTF-8 con BOM.

## Licenza

MIT

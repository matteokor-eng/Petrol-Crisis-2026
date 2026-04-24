Il 28 febbraio 2026, a seguito di attacchi militari statunitensi e israeliani sull'Iran, l'IRGC ha chiuso lo Stretto di Hormuz — arteria attraverso cui transita circa il 20% dell'offerta mondiale di petrolio, pari a ~15 milioni di barili al giorno. L'evento ha innescato il più grave shock energetico dalla crisi del 1973.
In poche settimane il prezzo del Brent è passato da $74.2 a $104.25 al barile (+51.5%), trascinando con sé i prezzi della benzina al dettaglio in tutto il mondo e generando pressioni inflazionistiche nei paesi più dipendenti dalle importazioni di petrolio.
Domande di ricerca:

Qual è stata la dinamica temporale dello shock sui prezzi del greggio?
Quali paesi hanno subito l'impatto maggiore e perché?
Esiste una differenza statisticamente significativa tra i prezzi del Brent nella fase Pre-Conflict e Active Conflict?
È possibile raggruppare i paesi per profilo di vulnerabilità energetica?


Obiettivo
Costruire un sistema di analisi end-to-end — dalla raccolta e pulizia dei dati alla dashboard interattiva — che permetta di:

Quantificare l'impatto dello shock petrolifero su 14+ paesi
Visualizzare la correlazione tra eventi geopolitici e variazioni di prezzo
Segmentare i paesi per livello di vulnerabilità tramite clustering
Validare statisticamente la differenza di prezzo tra le fasi del conflitto tramite A/B test


Struttura del Progetto
Final Project - Gruppo 4/
│
├── Data Source/
│   ├── Original Data/
│   │   ├── crude_oil_daily.csv          # Prezzi Brent & WTI giornalieri
│   │   ├── petrol_prices_comparison.csv # Prezzi benzina 14 paesi pre/post
│   │   ├── war_timeline.csv             # 20 eventi chiave del conflitto
│   │   ├── country_impact.csv           # Impatto economico per paese
│   │   └── pros_cons_analysis.csv       # Analisi pro/contro
│   │
│   └── Queries CSVs/
│       ├── Query - Oil price metrics before-during war.csv
│       ├── Query - Delta price comparison _ from 16 Feb.csv
│       ├── CTE Events Vs. Price Comparison Brent WTI.csv
│       └── Query - Pros-Cons Analysis Cleaned.csv
│
├── AB_test.ipynb                        # Test statistico Pre vs Active Conflict
├── clustering.ipynb                     # K-Means clustering paesi vulnerabili
├── petrol_prices_notebook.ipynb         # EDA prezzi benzina
└── Final_Project_gruppo 4.pbix          # Dashboard Power BI

Stack Tecnico
ToolUtilizzoPython (pandas, numpy, matplotlib, seaborn)EDA, pulizia dati, visualizzazioniscikit-learnK-Means clusteringscipy / numpyA/B test con bootstrap permutationSQL / CTEsQuery sui dati grezzi per estrarre metriche aggregatePower BI + DAXDashboard interattiva, modello dati Star SchemaGoogle ColabAmbiente di sviluppo notebook

Analisi Condotte
1. EDA — Prezzi Benzina (petrol_prices_notebook.ipynb)
Analisi esplorativa dei prezzi al dettaglio della benzina in 14 paesi prima e dopo il conflitto. Include distribuzioni per regione, confronto valutario in USD e identificazione dei paesi con maggiore variazione percentuale.
Finding principale: Pakistan (+20.66%), Sri Lanka (+17.8%) ed Etiopia (+18.4%) registrano gli aumenti più elevati, tutti paesi con alta dipendenza dalle importazioni e valute deboli.
2. Clustering (clustering.ipynb)
Segmentazione di 17 paesi in cluster di vulnerabilità energetica tramite K-Means su 4 variabili: Oil_Import_Pct, GDP_Impact_Pct, Inflation_Risk (encoded), Stock_Market_Change.
Cluster identificati:

Cluster 0 — Critical: Bangladesh, Etiopia, Pakistan (alta dipendenza, forte impatto PIL)
Cluster 1 — High: India, Giappone, Corea del Sud (dipendenza alta, economie più resilienti)
Cluster 2 — Medium/Low: Germania, Francia, USA (diversificazione energetica avanzata)

3. A/B Test (AB_test.ipynb)
Test statistico con bootstrap permutation (10.000 iterazioni) per verificare se la differenza di prezzo Brent tra fase Pre-Conflict e Active Conflict è statisticamente significativa.
H₀: μ(Active Conflict) = μ(Pre-Conflict)
H₁: μ(Active Conflict) > μ(Pre-Conflict)

Risultato: p-value < 0.001 → H₀ rigettata (α = 0.05)
Differenza media osservata: +$18.4/barile
4. Dashboard Power BI
Modello dati a Star Schema con 5 tabelle, 15+ misure DAX e 4 pagine tematiche:

Executive Overview — KPI cards, trend Brent/WTI, impatto Hormuz
Geopolitical Timeline — eventi del conflitto con color coding per categoria
Country Impact — mappa riempita, scatter plot dipendenza vs PIL, matrice vulnerabilità
Pros & Cons — analisi strutturata dei rischi e opportunità


Key Findings
MetricaValoreBrent (9 Mar 2026)$104.25/barile (+51.5% in 3 settimane)WTI (9 Mar 2026)$102.88/barile (+46.8%)Premio geopolitico Hormuz+14% sul prezzo BrentPaese più colpito (benzina)Pakistan +20.66%Paesi a vulnerabilità critica5 (Bangladesh, Pakistan, Etiopia, Sri Lanka, Filippine)Popolazione esposta (import >70%)~2.8 miliardiSignificatività A/B testp < 0.001

Come Riprodurre l'Analisi
Prerequisiti
bashpip install pandas numpy matplotlib seaborn scikit-learn scipy plotly
Esecuzione
bash# Clone del repository
git clone https://github.com/[tuo-username]/petrol-crisis-2026.git
cd petrol-crisis-2026

# Avvia i notebook in ordine
jupyter notebook petrol_prices_notebook.ipynb   # 1. EDA
jupyter notebook clustering.ipynb               # 2. Clustering
jupyter notebook AB_test.ipynb                  # 3. A/B Test
Per la dashboard Power BI apri Final_Project_gruppo 4.pbix con Power BI Desktop e aggiorna il percorso dei CSV in Power Query.

Fonti
FonteUtilizzoIMF World Economic OutlookImpatto PIL e inflazioneIEA Oil Market ReportDipendenza importazioni per paeseEIAPrezzi Brent/WTI storiciGlobalPetrolPrices.comPrezzi benzina al dettaglioAl Jazeera / The GuardianTimeline eventi conflittoGoldman Sachs ResearchAnalisi impatto mercati finanziariChatham HouseAnalisi geopolitica energeticaKaggle DatasetDataset originale

Nota Metodologica
I dataset utilizzati sono scenari simulati costruiti su fonti reali per scopi accademici. I dati riflettono dinamiche plausibili basate su letteratura economica e reportistica giornalistica, ma non costituiscono dati ufficiali certificati.

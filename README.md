# Pizza-ERP · 0.2
index.html in Chrome oder Firefox öffnen. Statische Lernanwendung für einen Haushalt. Alle Eingaben bleiben im lokalen Browserprofil. Für einen stabilen Speicherort denselben Browser und dieselbe Adresse verwenden. Die Daten werden beim Löschen der Browserdaten entfernt.

## Update von 0.1
Die bisherige Adresse im gleichen Browserprofil öffnen. Die Version steht oberhalb von „Arbeitsbereich“. Der Speicherschlüssel bleibt pizza.erp.v1. Unter BACKUP die Daten als JSON herunterladen und privat aufbewahren. Beim Wiederherstellen werden bestehende Einträge nach Bestätigung ersetzt. Kein automatischer Abgleich zwischen Geräten.

## Pizza Bebeto
- MM01: Öl mit ml anlegen. Bestehendes Öl mit MM02 von L auf ml umstellen. Buchungen, Aufträge und Stücklistenmengen werden dabei mit umgerechnet.
- Teigling als ST in Eigenfertigung anlegen. Unter MM02 Mindestlosgröße 2 setzen. Bei einer offenen Menge von 3 werden 3 geplant.
- CS01: Zutatenmenge und Bezugsmenge eingeben, etwa 300 g Mehl für 2 Teiglinge. Die Anzeige zeigt danach 150 g je Stück.
- Beim fremdbeschafften Leitungswasser über MM02 „Beschaffungsvorschlag erzeugen“ auf Nein stellen. MD04 zeigt den Wasserbedarf, ME53N enthält keine BANF dafür.

## Erster Durchlauf
1. MM01: Mehl (kg, F), Teig (kg, E), Pizza (ST, E) anlegen.
2. MIGO: 0,1 kg Mehl als Anfangsbestand einbuchen. MMBE zeigt den Bestand.
3. CS01: Für 1 Pizza 0,3 kg Teig, für 1 kg Teig 0,6 kg Mehl hinterlegen.
4. BP: Eine Kundin erfassen. VA01: Zwei Pizzen mit Wunschdatum erfassen.
5. MD02 ausführen. In ME53N erscheinen 0,26 kg Mehl, in MD04 die Mengen aller drei Stufen.
6. Optional CA01: Arbeitsvorgänge für Teig und Pizza in der gewünschten Reihenfolge erfassen.

Die Transaktionscodes sind Lernanalogien. Die App plant Mengen über alle Aufträge gemeinsam. ME53N zeigt berechnete Vorschläge; Einkauf, termingenaue Planung, Kapazitätsprüfung, Lieferungen, Faktura und Zahlungen sind spätere Schritte. MIGO unterstützt hier die Anfangsbestandsbuchung. Kundendaten und Rezepte gehören nicht ins Git-Repository.

## GitHub
index.html kann im Stammverzeichnis eines GitHub-Pages-Repositories ausgeliefert werden. Kein Build und keine externen Pakete erforderlich.

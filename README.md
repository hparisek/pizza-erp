# Pizza-ERP · 0.1
index.html in Chrome oder Firefox öffnen. Statische Lernanwendung für einen Haushalt. Alle Eingaben bleiben im lokalen Browserprofil. Für einen stabilen Speicherort denselben Browser und dieselbe Adresse verwenden. Die Daten werden beim Löschen der Browserdaten entfernt.

## Erster Durchlauf
1. MM01: Mehl (kg, F), Teig (kg, E), Pizza (ST, E) anlegen.
2. MIGO: 0,1 kg Mehl als Anfangsbestand einbuchen. MMBE zeigt den Bestand.
3. CS01: Für 1 Pizza 0,3 kg Teig, für 1 kg Teig 0,6 kg Mehl hinterlegen.
4. BP: Eine Kundin erfassen. VA01: Zwei Pizzen mit Wunschdatum erfassen.
5. MD02 ausführen. In ME53N erscheinen 0,26 kg Mehl, in MD04 die Mengen aller drei Stufen.
6. Optional CA01: Arbeitsvorgänge für Teig und Pizza in der gewünschten Reihenfolge erfassen.

Die Transaktionscodes sind Lernanalogien. Die erste Version plant Mengen über alle Aufträge gemeinsam. ME53N zeigt berechnete Vorschläge; Einkauf, termingenaue Planung, Kapazitätsprüfung, Lieferungen, Faktura und Zahlungen sind spätere Schritte. MIGO unterstützt hier die Anfangsbestandsbuchung. Kundendaten und Rezepte gehören nicht ins Git-Repository.

## GitHub
index.html kann im Stammverzeichnis eines GitHub-Pages-Repositories ausgeliefert werden. Kein Build und keine externen Pakete erforderlich.

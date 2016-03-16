# Aufbau des Systems
Das UniDEx-Modell arbeitet in einem Schichtmodell, das Datenflüsse zwischen den beteiligten Programmen und Programmteilen regelt. 

Die Erfassung von Daten in IBOS basiert auf dem IBOS-Datenmodell IDAS. Über das Datenmodell greifen die UniDEx-Anbieter (oder „Provider“) auf die Datenbank zu und lesen bzw. schreiben Daten von und für IBOS. Jeder Provider generiert eine oder mehrere Projektionen der Daten, d.h. die intern vorliegenden Daten werden aggregiert oder gefiltert und dann in einer zweiten Datenbank, separiert vom Produktivbetrieb, bereitgestellt. Kundenseitige Anwendungen greifen immer auf die Projektionen zu, niemals auf die interne Datenbank. Dadurch ist eine klare Trennung der Zuständigkeiten und einfachere Separierung der Abläufe möglich.

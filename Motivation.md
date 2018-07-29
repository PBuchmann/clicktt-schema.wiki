# Motivation des Projekts

Click-tt ist eine gewachsene und funktional ziemlich komplette Web-Anwendung, bei der es sich nicht alleine um einen Tischtennis-Ergebnisdienst handelt sondern auch um eine komplexe fachliche Anwendung vor allem für die Tischtennis-Verbände in Deutschland. Funktional ist Click-tt inzwischen so weit gewachsen, dass fast keine Wünsche offen bleiben.

Eine dieser fehlenden Funktionen ist eine bessere Unterstützung im Rahmen der Terminplanerstellung bei Nutzung des Terminmeldungsmoduls, das die Angabe von Wechsel- und Zusammenwünschen ermöglicht. Bei der Vergabe der Rasternummern werden hierbei die angegebenen Wünsche komplett außen vor gelassen.

Ich möchte nun zuerst einmal grundlegend auf die möglichen Arten der Terminplan-Erstellung eingehen. Terminpläne von Tischtennisklassen in Deutschland unterscheiden sich in vielen Aspekten deutlich und müssen vielseitige Anforderungen erfüllen. Dabei ist die Distanz der Orte, in denen die Mannschaften angesiedelt sind, ein Hauptkriterium. 

1. Ist die Distanz groß, dann werden Spiele vornehmlich am Wochenende durchgeführt. Dabei sind Doppelspieltage (zwei Spiele an einem Wochenende) oder sogar Koppelspiele (zwei Spiele an einem Tag) oft sinnvoll um Wege zu entfernt liegenden Orten möglichst zu optimieren. Zur Erstellung von Terminplänen solcher Klassen hat Click-tt ein Tool (Meinl-Generator) integriert. Außerdem haben sich Begegnungen am Wochenende in einigen Verbänden auch in niedrigen Klassen mir kürzeren Fahrtstrecken durchgesetzt.

2. Spiele in regionalen Klassen, bei denen Fahrtstrecken kurz sind, werden in einigen Verbänden überwiegend an Wochentagen gespielt und dies sind genau die Regionen um die es in meinem Projekt geht.

## Terminplanerstellung bei Vorliegen von Wechsel- und Zusammenwünschen

Grundsätzlich gibt es bei der Terminplanerstellung folgende grundlegend unterschiedliche Ansätze:

1. Jedes Spiel wird einzeln von einem zentralen Planer angelegt, so dass jede Mannschaft genau einmal pro Halbrunde gegen jede andere Mannschaft spielt. Jede Mannschaft hat in einer der beiden Begegnungen Heimrecht. Liegen Spieltage am Wochenende und sollen wegen großer Distanzen Doppelspiele und gegebenenfalls Koppelspiele genutzt werden, so können solche Nebenbedingungen im Rahmen einer individuellen Planung berücksichtigt werden. Ein automatischer Planer wie der Meinl-Generator muss in der Lage sein die vielen möglichen Kriterien individuell erfassbar zu machen und zu berücksichtigen.

2. Dezentrale Planung durch eine "Crowd": Hierbei organisieren Klassenleiter pro Klasse einen Klassentag (idealerweise nacheinander gestaffelt), an dem die jeweiligen Mannschaftsführer physisch oder virtuell anwesend sind und den anderen Mannschaftsführern Vorschläge zu Terminen machen. Jeder Mannschaftführer erstellt nun eine Liste der für seine Mannschaft gefundenen Termine uns schickt sie dem Klassenleiter. Dieser prüft die Termine und erfasst sie einzeln in Click-tt.
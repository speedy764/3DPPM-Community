# 3DPPM im Überblick

**Deutsch** | [English](3DPPM_DEMO_EN.md) · [Community](../README.md) · [Download](https://github.com/speedy764/3DPPM-Community/releases)

**Druckprofile systematisch entwickeln – vom ersten Testdruck bis zum bewährten Profil.**

3D-Print Profile Management (3DPPM) hilft dir, 3D-Druckeinstellungen gezielt zu optimieren, Druckversuche nachvollziehbar zu dokumentieren und ihre Ergebnisse zu vergleichen. So geht aus einzelnen Testdrucken ein reproduzierbares Profil hervor, dessen Entwicklung du auch später nachvollziehen und mit der 3D-Druck-Community teilen kannst.

> **Unser Beispiel:** Ein PLA-Testkörper mit 20 mm Sollmaß soll maßhaltig sein und eine saubere Oberfläche erhalten. Wir verändern gezielt die Außenwandgeschwindigkeit und beobachten das Ergebnis. Die folgenden Screenshots zeigen Beispieldaten aus der mit 3DPPM v0.1.769 veröffentlichten Hilfe; die Einstellungen sind keine allgemeine Druckempfehlung.

## 1. Profile und Versuche verwalten

In der **Profil- und Versuchsverwaltung** bleiben alle Informationen zu einer Druckaufgabe zusammen: Drucker, Filament, Düse, Slicer, Parameter, Versuche, Status und Bewertungen. Du siehst, was bereits ausprobiert wurde und welcher Versuch ausgewählt ist.

![Profil- und Versuchsverwaltung mit Workflow-Fortschritt, Versuchsliste, Parametern und Bewertung](images/demo/de/01-profile-management.png)

## 2. Ein Profil erstellen

Du kannst ein Profil aus einer **3MF-Datei**, einem **JSON-Slicerprofil**, einer **3DPPM-Vorlage** oder manuell erstellen.

![Vier Möglichkeiten, ein neues Profil anzulegen](images/demo/de/02-create-profile.png)

Definiere anschließend das Primärziel, die konkrete Druckumgebung, die zu untersuchenden Parameter und die Bewertungskriterien. In unserem Beispiel stehen **Maßhaltigkeit und Oberflächenqualität** im Mittelpunkt. Die Schichthöhe und die Anzahl der Wandlinien bleiben konstant.

![Profileditor mit Druckumgebung, Druckparametern, Zielbeschreibung und gewichteten Bewertungskriterien](images/demo/de/03-profile-definition.png)

## 3. Der geführte Workflow

3DPPM zeigt dir den Fortschritt und führt dich von der Profildefinition über die Kriterien und die Baseline zu den Versuchsbewertungen und dem Profilabschluss. Die geführte Arbeitsweise macht sichtbar, welche Schritte bereits erledigt sind und welche noch fehlen.

![Workflow-Fortschritt mit fünf Phasen: Profil definieren, Kriterien und Wichtung, Baseline, Versuche bewerten, Profil abschließen](images/demo/de/04-guided-workflow.png)

**Dein Ablauf:** Profil definieren → Versuche definieren → Versuche drucken → Versuche bewerten → Profil abschließen.

## 4. Druckversuche definieren, drucken und bewerten

Die Baseline V00 dokumentiert die Ausgangseinstellungen. Für einen weiteren Versuch kannst du einen vorhandenen Versuch als Ausgangspunkt nutzen und gezielt einzelne Parameter verändern. In V02 reduzieren wir die Außenwandgeschwindigkeit von **60 auf 40 mm/s**. Beschreibungen, Notizen und Bilder halten fest, was tatsächlich gedruckt und beobachtet wurde.

![Versuch bearbeiten: der Ausgangswert und der geänderte Wert der Außenwandgeschwindigkeit sind sichtbar](images/demo/de/05-edit-experiment.png)

Nach dem Druck bewertest du die Qualität anhand der festgelegten Kriterien oder erfasst Messwerte, Sollwerte und Toleranzen. Hier wird die Maßhaltigkeit anhand einer Messreihe beurteilt.

![Messwerterfassung mit Sollmaß, Toleranz, Istwerten und berechneten Abweichungen](images/demo/de/06-measurements.png)

## 5. Versuche vergleichen und den besten auswählen

Die **Versuchsauswertung und der Vergleich** stellen Bewertungen, Parameterwerte und Änderungen gegenüber. Im Beispiel erreicht V00 eine Gesamtbewertung von 2,5/5, V01 von 3,5/5 und V02 von 5/5. Du entscheidest, welcher Versuch das Ziel am besten erfüllt, und kennzeichnest ihn mit dem goldenen Stern.

![Versuchsauswertung mit Parametervergleich, Bewertungsvergleich, Diagramm und ausgewähltem besten Versuch V02](images/demo/de/07-experiment-evaluation.png)

## 6. Das Profil abschließen und weiterverwenden

Die **Profilauswertung** fasst die gesamte Versuchsreihe zusammen: Zielerreichung, Qualitätsbewertung, Versuchsentwicklung und finale Parameter. In diesem Beispiel liefert V02 eine gute Oberfläche bei einem Mittelwert von 20,00 mm. Die Außenwandgeschwindigkeit wird mit 40 mm/s als Ergebnis dokumentiert.

![Abgeschlossenes Profil mit finalen Druckparametern, Versuchsentwicklung, Qualitätsauswertung und dokumentiertem Ergebnis](images/demo/de/08-profile-evaluation.png)

Damit bleibt nicht nur die Einstellung erhalten, sondern auch das Wissen, **warum sie gewählt wurde**. Das fertige Profil kann als Grundlage für weitere Versuche dienen, über die verfügbaren Exportfunktionen weiterverwendet oder als 3DPPM-Profil ausgetauscht werden.

## Jetzt selbst ausprobieren

- [3DPPM herunterladen](https://github.com/speedy764/3DPPM-Community/releases)
- [Erste Schritte](ERSTE_SCHRITTE.md) · [Häufige Fragen](FAQ_DE.md)
- [Erfahrungen, Fragen und Funktionswünsche in der Community teilen](https://github.com/speedy764/3DPPM-Community/issues)

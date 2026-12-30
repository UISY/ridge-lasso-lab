# Ridge & Lasso – ML Learning Lab 14

Interaktives deutschsprachiges Lernlabor zu regularisierter linearer Regression. Vergleicht Ordinary Least Squares (OLS), Ridge (L2) und Lasso (L1) auf identischen synthetischen Prozessdaten.

**[Lernmodul öffnen](https://uisy.github.io/ridge-lasso-lab/)** · [ML Learning Lab](https://uisy.github.io/ml-learning-lab/)

## Bedienung

- Wähle Maßabweichung in der Fertigung oder Energieverbrauch einer Anlage.
- Ändere die Regularisierungsstärke α (0,001–10, logarithmisch), die Ähnlichkeit zweier Messgrößen und die simulierte Messrauschstärke.
- Vergleiche Trainings- und Validierungs-RMSE sowie die sechs standardisierten Modellkoeffizienten.
- Beobachte den Regularisierungspfad eines gewählten Merkmals; animiere den α-Verlauf oder setze das Experiment zurück.
- Wechsle zwischen Hell- und Dunkelmodus (standardmäßig dunkel).

## Modell und Mathematik

Die Anwendung erzeugt deterministisch zwei getrennte Datensätze mit 64 Trainings- und 100 Validierungspunkten. Sechs Merkmale werden mit vorgegebenen Offsets und Skalierungen in physikalisch benannte Einheiten transformiert. Die Standardisierung verwendet ausschließlich Mittelwert und Standardabweichung der Trainingsdaten. Validierungsdaten werden mit denselben Parametern transformiert. Der Zielwert wird für die Schätzung um seinen Trainingsmittelwert zentriert; der Intercept ist unbestraft.

Die normierte Zielfunktion ist SSE/(2n) plus α/2 · Summe der quadrierten Gewichte für Ridge beziehungsweise α · Summe der absoluten Gewichte für Lasso. OLS und Ridge lösen das lineare Gleichungssystem per Cholesky-Zerlegung; Lasso nutzt zyklischen Koordinatenabstieg mit Soft-Thresholding und überprüft die KKT-Optimalitätsbedingungen. Ein exakt null gesetzter Lasso-Koeffizient wird zusätzlich mit einem Stern markiert. Koeffizienten sind in der Zielgrößeneinheit pro Trainings-Standardabweichung des Merkmals angegeben.

Ridge verkleinert Gewichte typischerweise kontinuierlich, während Lasso exakte Nullen ermöglichen kann. Bei korrelierten Merkmalen ist die ausgewählte Variable nicht zwingend kausal relevant. Der numerisch gleiche α-Wert entspricht aufgrund der verschiedenen Strafen nicht identischer Modellkomplexität.

## Einschränkungen

Ausschließlich synthetische Daten und illustrative industrielle Szenarien; keine realen Produktionsmesswerte oder Modellfreigaben. Die Validierungsdaten dienen dem Modellvergleich und der Hyperparameterauswahl, nicht als abschließender unabhängiger Test. In echten Anwendungen sollte ein separater Testsatz und/oder Kreuzvalidierung verwendet werden. Keine externe API, keine Anmeldung, keine Bibliothek, kein Backend.

## Lokal starten

Öffne index.html im Browser. Kein Build-Schritt erforderlich. Das Layout ist responsiv und berücksichtigt reduzierte Bewegung.

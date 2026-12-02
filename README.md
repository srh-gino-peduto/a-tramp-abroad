# A Tramp Abroad

In sieben Etappen bauen Sie einen kleinen Reiseplaner. Für den ersten Termin genügt **Etappe 1**. [Aktuellen Unterrichtsstand ansehen](https://srh-gino-peduto.github.io/a-tramp-abroad/)

## Start unter Windows

1. Öffnen Sie **Visual Studio Code**. Drücken Sie **Strg + Umschalt + P** und wählen Sie **Git: Klonen** (englisch **Git: Clone**).
2. Fügen Sie diese Adresse ein und drücken Sie die Eingabetaste: `https://github.com/srh-gino-peduto/a-tramp-abroad.git`
3. Wählen Sie einen Speicherort, zum Beispiel **Dokumente**. VS Code legt dort den Ordner **a-tramp-abroad** an. Klicken Sie anschließend auf **Öffnen**.
4. Öffnen Sie den Ordner **a-tramp-abroad** im Windows-Datei-Explorer. Doppelklicken Sie auf **index.html**. Die Reiseseite erscheint im Browser.

**Falls „Git: Klonen“ fehlt:** Öffnen Sie das [Repository auf GitHub](https://github.com/srh-gino-peduto/a-tramp-abroad). Wählen Sie **Code → Download ZIP**. Klicken Sie im Windows-Datei-Explorer mit der rechten Maustaste auf die ZIP-Datei und wählen Sie **Alle extrahieren**. Öffnen Sie in VS Code über **Datei → Ordner öffnen** den entpackten Ordner mit der Datei **index.html**. Doppelklicken Sie im Datei-Explorer auf diese Datei.

**Erste Kontrolle:** Öffnen Sie im Browser mit **F12** die Entwicklertools und wählen Sie **Konsole**. Dort steht **Porto**. Bearbeiten Sie JavaScript in `app.js` und CSS in `style.css`. Speichern Sie Änderungen mit **Strg + S** und laden Sie die Seite im Browser mit **F5** neu.

## Etappe 1 · Wie lange bleiben wir?

In `app.js` steht Porto als Objektliteral. Ergänzen Sie die Eigenschaft `nights` mit der Zahl 3. Schreiben Sie eine Funktion `matchesDuration(destination, input)`. Die Eingabe kommt später aus einem Formular und ist deshalb Text. Geben Sie mit `return` zurück, ob die gewünschte Dauer genau zur Zahl im Objekt passt.

**Probe:** Testen Sie die Eingaben `"3"` und `"30"`. Sagen Sie die Rückgaben beim strikten Vergleich zuerst ohne, dann mit Umwandlung durch `Number` voraus. Prüfen Sie Ihre Vermutungen in der Konsole.

<details>
<summary>Etappe 2 · Ein wechselnder Reisetipp</summary>

Schreiben Sie eine Funktion, die aus einem Ziel den Satz „Porto liegt in Portugal.“ zusammensetzt und zurückgibt. Suchen Sie den Absatz mit `getElementById` und zeigen Sie die Rückgabe mit `textContent` an. Ändern Sie zum Test Stadt und Land im Objekt.

**Experiment:** Entfernen Sie die Skripteinbindung am Seitenende. Schreiben Sie die Einbindung für `app.js` selbst in den `head`. Laden Sie die Seite neu, lesen Sie die Konsolenmeldung und ergänzen Sie dann `defer`. Erklären Sie in einem Satz, wann das Skript jetzt auf den Absatz zugreift.

</details>

<details>
<summary>Etappe 3 · Eine Route aus Daten</summary>

Legen Sie die beiden Städtenamen in einem mit `const` deklarierten Array ab. Hängen Sie mit `push` ein Ziel Ihrer Wahl an. Leeren Sie die Liste im HTML. Erzeugen Sie für jeden Namen ein `li`, setzen Sie Text und Klasse `stop` und hängen Sie das Element an die Route an.

**Probe:** Notieren Sie die Reihenfolge im Array und vergleichen Sie sie mit der Seite. Versuchen Sie anschließend **nur in der Browserkonsole**, der Array-Variablen ein leeres Array zuzuweisen. Wie heißt der Fehler? Welchen Inhalt hat das Array danach noch?

</details>

<details>
<summary>Etappe 4 · Ein Klick auf die Route</summary>

Ergänzen Sie unter der Route einen Button mit eigener ID und einen leeren Absatz. Schreiben Sie eine benannte Funktion, die das letzte Kind von `route` über `children` und einen berechneten Index findet. Zeigen Sie im Absatz „Letzter Halt: …“ mit dem gefundenen Namen an.

Verbinden Sie den Button über `querySelector` und `addEventListener` mit der Funktion. **Probe:** Beim Laden soll der Absatz leer bleiben. Erst ein Klick zeigt den letzten Halt. Hängen Sie eine weitere Stadt ans Array und testen Sie erneut. Warum benötigen Sie bei `children` einen Index, bevor Sie den Text einer einzelnen Etappe lesen können? Begründen Sie die Schreibweise des ID-Selektors und erklären Sie, was Klammern am Funktionsnamen beim Registrieren ändern würden.

</details>

<details>
<summary>Etappe 5 · Etappe oder Zwischenstopp?</summary>

Fügen Sie nach dem Aufbau der Route innerhalb der ersten Etappe eine Unterliste mit zwei Zwischenstopps ein. Geben Sie beiden Einträgen die Klasse `stop`. Zählen Sie mit `querySelectorAll` und `length` zuerst nur die direkten Etappen der Route, dann alle Etappen einschließlich der Zwischenstopps. Sagen Sie beide Anzahlen vor dem Test voraus.

Markieren Sie mit `for...of` und `classList.add` beide Zwischenstopps als `visited`. Die passende Regel steht in `style.css`.

**Fehlersuche:** Der folgende Versuch soll den Zwischenstopps einen neuen Namen geben. In der Konsole erscheint kein Fehler, aber auch kein Name ändert sich. Prüfen Sie erst die Trefferzahl, dann die Anweisung in der Schleife. Korrigieren Sie beide Ursachen und erklären Sie, weshalb JavaScript die ursprünglichen Zeilen ausführen konnte.

```js
const stops = document.querySelectorAll("#route li li.stops");
for (const stop of stops) {
  stop.textContent === "Altstadt";
}
```

</details>

<details>
<summary>Etappe 6 · Eigene Reisenotizen</summary>

Schreiben Sie in `app.js` eine Klasse `TravelJournal`. Der Konstruktor speichert den Stadtnamen und legt für jedes Heft ein eigenes leeres Array an. Die Methode `addNote(text)` nimmt höchstens zwei Notizen pro Heft auf. Gibt es noch Platz und ist der Text nicht leer, hängt sie ihn an und gibt `true` zurück. Andernfalls gibt sie `false` zurück.

**Probe:** Legen Sie je ein Heft für Porto und Coimbra an. Probieren Sie am Porto-Heft nacheinander einen leeren Text und drei verschiedene Reisetipps aus. Notieren Sie vor jedem Aufruf die erwartete Rückgabe und die Anzahl der gespeicherten Notizen in beiden Heften. Prüfen Sie Ihre Vorhersagen in der Konsole. Woran erkennen Sie, auf welches Heft sich `this` bezieht?

</details>

<details>
<summary>Etappe 7 · Ein Reisetipp für Porto</summary>

Ergänzen Sie unter der Route ein beschriftetes Textfeld, einen Button „Tipp merken“ und eine leere Liste. Verwenden Sie für Porto ein leeres `TravelJournal` aus Etappe 6. Legen Sie es einmal beim Laden der Seite an.

Rufen Sie bei jedem Klick `addNote(text)` mit der Eingabe auf. Nur wenn die Methode `true` zurückgibt, soll der Tipp als neuer Listeneintrag erscheinen. Leeren Sie dann das Textfeld. So entscheidet das Reiseheft, welche Tipps auf die Seite kommen.

**Probe:** Klicken Sie zuerst mit leerem Feld. Versuchen Sie danach nacheinander „Am Douro spazieren“, „Die Markthalle besuchen“ und „Über die Brücke laufen“. Welche Tipps erwarten Sie in der Liste? Prüfen Sie Ihre Vorhersage im Browser.

</details>

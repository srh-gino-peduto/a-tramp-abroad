# Mein Reiseheft

Aus zwei Etappen wird nach und nach ein kleiner Reiseplaner. Für den ersten Termin genügt **Etappe 1**.

## Start

```sh
git clone https://github.com/srh-gino-peduto/reiseheft.git
cd reiseheft
```

Öffne den Ordner im Editor und `index.html` im Browser. Öffne mit F12 die Konsole. Dort steht beim Laden **Porto**. Nach jeder Änderung speichern und die Seite neu laden. Du brauchst keine Pakete und keinen Server.

## Etappe 1 · Wie lange bleiben wir?

In `reise.js` steht Porto als Objektliteral. Ergänze die Eigenschaft `naechte` mit der Zahl 3. Schreibe eine Funktion `passtZurDauer(reiseziel, eingabe)`. Die Eingabe kommt später aus einem Formular und ist deshalb Text. Gib mit `return` zurück, ob die gewünschte Dauer genau zur Zahl im Objekt passt.

**Probier es aus:** Rufe die Funktion für Porto mit `"3"` und mit `"30"` auf. Gib beide Rückgaben in der Konsole aus. Was passiert beim strikten Vergleich, wenn du die Eingabe nicht mit `Number` umwandelst?

<details>
<summary>Etappe 2 · Ein wechselnder Reisetipp</summary>

Schreibe eine Funktion, die aus einem Ziel den Satz „Porto liegt in Portugal.“ zusammensetzt und zurückgibt. Zeige die Rückgabe mit `textContent` im vorhandenen Absatz an. Suche den Absatz mit `getElementById`. Ändere zum Test Stadt und Land im Objekt.

**Experiment:** Verschiebe die Einbindung von `reise.js` vom Seitenende in den `head`. Lade neu und lies die Meldung in der Konsole. Ergänze dann `defer`. Wann findet dein Skript den Absatz? Erkläre das in einem Satz.

</details>

<details>
<summary>Etappe 3 · Eine Route aus Daten</summary>

Lege die beiden vorhandenen Städtenamen in einem mit `const` deklarierten Array ab. Hänge mit `push` ein Ziel deiner Wahl an. Leere die Liste im HTML. Erzeuge in JavaScript für jeden Namen ein `li`, setze Text und Klasse `etappe` und füge es in die Route ein.

**Probe:** Vertausche zwei Namen im Array. Nach dem Neuladen muss die Liste dieselbe Reihenfolge zeigen wie das Array. Ersetze anschließend **nur in der Browserkonsole** das gesamte Array durch ein leeres Array, indem du dem Variablennamen `[]` zuweist. Welchen Fehler meldet der Browser? Prüfe, welche Namen danach noch im Array stehen.

</details>

<details>
<summary>Etappe 4 · Ein Klick auf die Route</summary>

Ergänze unter der Route einen Button mit eigener ID und einen leeren Absatz. Schreibe eine benannte Funktion, die das **letzte** Kind von `route` über `children` und einen berechneten Index findet. Weise dem Absatz den Text „Letzter Halt: …“ mit dem gefundenen Namen zu.

Verbinde den Button über `querySelector` und `addEventListener` mit der Funktion. **Probe:** Beim Laden bleibt der Absatz leer. Erst ein Klick zeigt den letzten Halt. Hänge ein weiteres Ziel ans Array und teste erneut. Erkläre, wie du die ID im Selektor kennzeichnest und was Klammern am Funktionsnamen beim Registrieren ändern würden.

</details>

<details>
<summary>Etappe 5 · Etappe oder Zwischenstopp?</summary>

Füge nach dem Aufbau der Route innerhalb der ersten Etappe eine kleine Unterliste mit zwei Zwischenstopps ein. Gib auch ihren Einträgen die Klasse `etappe`. Ermittle mit `querySelectorAll` einmal alle Einträge dieser Klasse in der Route und einmal nur die direkten Kinder mit dieser Klasse. Sage beide Anzahlen voraus und prüfe sie mit `length`.

Markiere mit einer `for...of`-Schleife und `classList.add` nur die beiden Zwischenstopps als `besucht`. Nutze dafür die vorhandene CSS-Regel. **Fehlersuche:** Entferne im Klassenselektor versuchsweise den Punkt. Prüfe die Trefferzahl, bevor du den Fehler wieder behebst.

</details>

<details>
<summary>Etappe 6 · Eigene Reisenotizen</summary>

Schreibe in `reise.js` eine Klasse `Reiseheft`. Der Konstruktor speichert den Namen der Stadt und legt für jedes Heft ein eigenes leeres Array für Notizen an. Die Methode `notiere(text)` soll leere Texte ablehnen und `false` zurückgeben. Einen Text mit Inhalt hängt sie an und gibt `true` zurück.

**Probe:** Lege je ein Heft für Porto und Coimbra an. Rufe die Methode am Porto-Heft erst mit „Markthalle besuchen“, dann mit einem leeren Text auf. Notiere vor jedem Aufruf die erwartete Rückgabe und die erwartete Anzahl der Notizen in beiden Heften. Prüfe anschließend in der Konsole. Woran erkennst du, zu welchem Heft `this` beim Aufruf gehört?

</details>

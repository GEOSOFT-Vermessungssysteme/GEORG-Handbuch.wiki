### Variabler-Betrag

Wenn ein einfacher Textbaustein einen Endbetrag vorschlagen soll, muss dieser folgendermaßen aufgebaut sein:

```
?80?
[1]{\b Vermessungsunterlagen}

```

Der Textbaustein öffnet bei der Berechnung ein Abfragefenster. Hier wird der Wert 80,00 € vorgeschlagen. Es gibt die Möglichkeit diesen zu ändern.

**Der Ausdruck muss in der ersten Zeile stehen.**



### Fester-Betrag

Soll ein einfacher Textbaustein direkt einen Endbetrag ausgeben, muss dieser folgendermaßen aufgebaut sein:

```
$80$
[1]{\b Vermessungsunterlagen}
```

**Der Ausdruck muss in der ersten Zeile stehen.**


### Min/Max-Betrag

Es ist möglich, dem kompletten Textbaustein einen Minimal-,bzw. Maximalbetrag zu geben. Schreiben Sie dazu folgendes in die erste Zeile des Textbausteins:

```
Minimalbetrag: /MIN=100/
Maximalbetrag: /MAX=200/
```

**Der Ausdruck muss in der ersten Zeile stehen.**
 

### Multiplikatoren

Die Eingabe erfolgt je Zeile

| Beispiel                              | Bedeutung                                |
| ------------------------------------- | ---------------------------------------- |
| @Std@ Stunden (ÖbVI) * 50 €           | Öffnet Abfragefenster in dem beide Variablen abgefragt werden. |
| @Std@ Stunden (ÖbVI) * $(15.1) €      | Öffnet Abfragefenster in dem beide Variablen abgefragt werden. Der zweite Wert wird aus der Wertetabelle entnommen. |
| @Std=2@ Stunden (ÖbVI) * $(15.1) €    | Öffnet Abfragefenster in dem beide Variablen abgefragt werden. Für den ersten Wert wird 2 vorgeschlagen. Der zweite Wert wird aus der Wertetabelle entnommen. |
| @2<Std@ Stunden (ÖbVI) * $(15.1) €    | Die Anzahl hat den Minimalbetrag 2.      |
| @Std<10@ Stunden (ÖbVI) * $(15.1) €   | Die Anzahl hat den Maximalbetrag 10.     |
| @5<Std<10@ Stunden (ÖbVI) * $(15.1) € | Die Anzahl hat den Minimalwert 5 und den Maximalwert 10. |
| @Std@ Stunden * 60<"120" €/Std.       | Mindestens 60 €, Vorschlag in Anführungszeichen |
| @Std@ Stunden * "120"                 | Höchstens 180 €                          |
| @Std@ Stunden * 60<"120"              | Mindestens 60 €, höchstens 180 €         |
| @Std@ Stunden * 60<120                | Mindestens 60 €, höchstens 180 €         |
| @Std@ Stunden * 360<<"120" €/Std.     | Mindestens 360 € (Teilsumme)             |
| @Std@ Stunden * "120"<                | Höchstens 960 € (Teilsumme)              |
| @Std@ Stunden * 360<<"120"<           | Mind. 360 €, Höchst. 960 € (Teilsumme)   |
| @Std@ Stunden * 360<<120<             | Mind. 360 €, Höchst. 960 € (Teilsumme)   |
| @Std@ Stunden * @betrag=!!!@ €/Std.   | Multiplikation zweier Variablen (siehe 1.6.1.) |
| @Std@ Stunden (ÖbVI) * 50 € @sum@     | Teilsumme am Ende der Zeile.             |


### Prozentberechnung

| Beispiel                 | Bedeutung                                |
| ------------------------ | ---------------------------------------- |
| 6% von @betrag@ €        | Öffnet Abfragefenster in dem der Prozentsatz, sowie der Betrag abgefragt werden. |
| 6% von @betrag=100@ €    | Als Betrag werden 100 € vorgeschlagen.   |
| $(2)% von @betrag=100@ € | Der Prozentsatz wird aus der Wertetabelle entnommen. Als Betrag werden 100 EURO vorgeschlagen. |
| 6% von @Betrag<100@ €    | Höchstens 100 € als Betrag               |
| 6% von @50<Betrag@ €     | Mindestens 50 € als Betrag               |
| 6% von @50<Betrag<100@ € | Mind. 50 €, Höchstens 100 €              |
| 5<"6"% von @Betrag@ €    | Mindestens 5% als Prozentsatz, Vorschlag in Anführungszeichen |
| "6">7% von @Betrag@ €    | Höchstens 7% als Prozentsatz, Vorschlag in Anführungszeichen |
| 10<16<20% von @Betrag@ € | Mind. 10%, Höchstens 20%                 |
 

### Auftragsvariablen

In Textbausteinen können alle Schriftverkehrs-Auftragsvariablen verwendet werden.

Nachfolgend ein paar Beispiele:

```
@aufinfo1@
@aufinfo2@
@aufinfo3@
@aufinfo4@

@auftragswert@
@aufwandswert@
@bodenwert@
@gebwert@

```

### Sonstiges

 

| Beispiel                 | Bedeutung                         |
| ------------------------ | --------------------------------- |
| @Datum=&heute@           | Heutiges Datum wird vorgeschlagen |
| @Anzahl Trennstücke=&ts@ | Anzahl der Trennstücke            |
| @!Summe@                 | Komplettsumme des aktuellen TBS   |

Man kann am Ende des Textbausteins den Gesamtbetrag nur zu einem bestimmten Prozentsatz berechnen lassen. Dieser wird dann am Ende der Berechnung abgefragt:

```
@Datum=&heute@ Heutiges Datum wird vorgeschlagen
```

 

Es ist auch möglich, anstatt nur einen Prozentsatz zu berechnen, einen Faktor zu berechnen:

```
@!Faktor=2@
```

#### Beträge aus anderen Rechnungsposten

| Beispiel      | Bedeutung                                |
| ------------- | ---------------------------------------- |
| @Betrag=!@    | Betrag des vorherigen Rechnungsposten    |
| @Betrag=!!@   | Betrag des ersten Rechnungsposten, dessen Betrag ungleich 0 ist |
| @Betrag=!!!@  | Betrag der Summe aller Rechnungsposten   |
| @Betrag=!!!!@ | Betrag der Komponentensumme              |
| @Betrag=.@    | Betrag des nächsten Rechnungsposten      |
| @Betrag=:@    | Betrag des aktuellen Rechnungsposten     |
| @ref@         | Auswahl des Rechnungspostens über ein Auswahlfenster |


#### "Einfach" ohne Abfragedialog

Bei Textbausteinen des Typs "Einfach" besteht die Möglichkeit, den Textbaustein mit den eingetragenenen Defaultwerten zu berechnen, ohne dies explizit in dem Dialog zu bestätigen. Diese Art der Berechnung funktioniert allerdings nur mit Zeilen der Typen "Prozentberechnung", sowie "Multiplikation".
Um einen Textbaustein als "Textbaustein ohne Abfragedialog" zu deklarieren müssen Sie folgende Begrifflichkeit ans Ende der Textbaustein-Bezeichnung setzen: "**[ohneDlg]**". 


![EPGGP](https://raw.githubusercontent.com/GEOSOFT-Vermessungssysteme/GEORG-Handbuch/main/grafiken/textbausteine/epgp.gif?raw=true)

**\*Textbaustein "Einfach" mit dem "ohne Dialog"-Tag in der Bezeichnung.***


### Textbaustein Formel

Mit Formeltextbausteinen können Sie eigene Textbausteine „programmieren“. Aufgrund der vielfältigen Möglichkeiten ist die Nutzung von Formeltextbausteinen recht komplex.
Formeltextbausteine sollten nur von Benutzern nach einer entsprechenden Schulung durch GEOSOFT verändert werden!

Nachdem innerhalb des Fenster „Textbausteine bearbeiten“ ein TBS ausgewählt wurde ist der Typ auf „Formel“ einzustellen. Nach Anwahl des neuen Button „Formeleditor“ können dort Formeln aus verschiedenen Formeltypen erstellt werden.


## Formel-Typen


Folgende Typen werden zur Zeit unterstützt:TextFormelAbfrage Wert/TextAbfrage ComboboxAbfrage MultiplikatorAbfrage ProzentTabelle 1D / 2DBedingung IF / ELSE / END IFListe Start / Ende **Auftragsvariablen** In Textbausteinen können alle Schriftverkehrs-Auftragsvariablen verwendet werden.  Wichtig ist, dass diese mit **"@auftrag."**beginnenNachfolgend ein paar Beispiele:`@auftrag.auftragswert@@auftrag.auftragsarbeit@@auftrag.bodenwert@@auftrag,gebäudewert@` **Tabelle 1D / 2D** Bei Tabellen des Typs 1D bzw. 2D haben Sie die Möglichkeit sich zum Beispiel einen Wertebereich für den Bodenwert ausgeben zu lassen!
Schreiben Sie im Text des Textbausteins dazu einfach **@Suchwert_von@** bzw. **@Suchwert_bis@.**

![Tabelle](https://raw.githubusercontent.com/GEOSOFT-Vermessungssysteme/GEORG-Handbuch/main/grafiken/textbausteine/tabelle_vonbis1.gif)

**Eintragung der Variable in den Formelposten "Tabelle"**


### Alphanumerische Tabellen

Bei Tabellen des Typs 1D ist es möglich einen alphanumerischen Suchwert einzugeben.
Geben Sie dazu einfach einen Suchwert in "Hochkommatas" ein.

Im folgenden Beispiel liefert der Suchwert "441GR" folgendes Ergebnis: 50

Beispiel alphanumerische Tabelle:

```
441GR;50
441L;500
441PR;250
```

Beinhaltet die Tabelle den angegebenen Suchwert nicht, wird als Wert 0 zurückgegeben!


### EP/GP Text - Bausteine 

EP/GP Rechnungen sind aufgebaut wie gewöhnliche Verkaufsrechnungen mit der Artikelbezeichnung, der Anzahl, dem Einzelpreis und dem Gesamtpreis des jeweiligen Artikels. Rechnungen dieser Art werden ausschließlich verwendet z.B. für den Verkauf von Kartenmaterial oder für die Abrechnung von Stunden. In der Artikelrechnung können keine normalen Textbausteine oder Tabellen der HOAI bzw. der GO verwendet werden. 
Bei den Textbausteinen für eine Artikelrechnung müssen besondere Vorgaben beachtet werden:

- Die Textbaustein Bezeichnung muss  mit einem geklammertem M [M] enden. *"AUSLAGEN bei Gutachten  [M]"*
- Jedes abzurechnende Elemente muss im Text durch , eingefasst werden

**Beispiel:**

![EPGP](https://raw.githubusercontent.com/GEOSOFT-Vermessungssysteme/GEORG-Handbuch/main/grafiken/textbausteine/epgp.gif)



- Für jedes im Text definierte Abfrage-Element (m1, m2, m3...) muss im Formeleditor folgende Variablen angelegt werden

| Variablen-Name | TYP                 | automatisch addieren | Bedeutung                                |
| -------------- | ------------------- | -------------------- | ---------------------------------------- |
| m1             | Abfrage Wert / Text | ja                   | Hier wird die Anzahl der abzurechnenden Elemente abgefragt |
| ep1            | Formel              | ja                   | Einzelpreis                              |
| gp1            | Formelm1 * ep1      | ja                   | Gesamtpreis berechnen                    |
| m2             | Abfrage Wert / Text | ja                   | Hier wird die Anzahl der abzurechnenden Elemente abgefragt |
| ep2            | Formel              | ja                   | Einzelpreis                              |
| gp2            | Formelm2 * ep2      | ja                   | Gesamtpreis berechnen                    |

**Beispiel:**

![Textbausteine bearbeiten](https://raw.githubusercontent.com/GEOSOFT-Vermessungssysteme/GEORG-Handbuch/main/grafiken/textbausteine/epgp2.gif)


### DIM Variablen

Der Begriff DIM steht für Dimensionierung. Mit dem Befehl DIM bereits im **Textbaustein-Text** Variablen erstellen und Werten zuweisen.

Auf diese Variablen greifen Sie im Formeleditor wie gewohnt zu. 

Beispiel:

```
dim kostenproseite=0,40
Erstellung von @Anzahl_Gutachten@ Mehrausfertigung(en) des Gutachtens (Erstausfertigung ohne Berechnung)
inkl. Binden und Versand
Seiten/Ausf.: @Anzahl_Farbseiten@
Kosten pro Seite: @kostenproseite@ €
Seiten insgesamt @multiplikator@
```

**Der Ausdruck muss in der ersten Zeile stehen.**


<a name="tbstim"></a>
## Textbaustein TIM

Der TIM-Textbaustein dient zur Übernahme von TIM Daten. Haben Sie kein TIM erworben (d.h. fehlende Anbindung), so steht der TIM Textbaustein nicht zur Verfügung.

Der TIM-Textbaustein kann

- Stunden
- Kilometer und oder
- Materialien

enthalten.


### Stunden

Es ist nur noch eine Zeile erforderlich. Diese wird dupliziert.

| Variablen-Name | Bedeutung                                |
| -------------- | ---------------------------------------- |
| @s@            | Stunden                                  |
| @ads@          | Außendienst-Stunden                      |
| @ids@          | Innendienst-Stunden                      |
| @Std@          | Stunden mit fester Nachkommastellen-Anzahl |
| @adStd@        | Außendienst-Stunden mit fester Nachkommastellen-Anzahl |
| @idStd@        | Innendienst-Stunden mit fester Nachkommastellen-Anzahl |
| @Art@          | "Außen" oder "Innen"                     |
| @AI@           | "A" oder "I"                             |
| @b@            | Beruf (Stundensatz Bezeichnung)          |
| @kz@           | Stundensatz Kennzeichen                  |
| @gh@           | Stundensatz €/Std. hoheitlich            |
| @gz@           | Stundensatz €/Std. zivil                 |
| @gz2@          | Stundensatz €/Std. zivil 2               |
| @gz3@          | Stundensatz €/Std. zivil 3               |
| @gz4@          | Stundensatz €/Std. zivil 4               |
| @gz5@          | Stundensatz €/Std. zivil 5               |
| @gzi@          | Stundensatz €/Std. individuell           |
| @sum@          | Teilsumme                                |
| @zeitraum@     | gibt das jüngste und älteste Datum der gefilterten TIM-Stunden aus |
| @zeitraumvon@  | gibt das jüngste Datum der gefilterten TIM-Stunden aus |
| @zeitraumbis@  | gibt das älteste Datum der gefilterten TIM-Stunden aus |

**Beispiel**

```
@s@ @Art@dienststunden (@b@) à @gh@ €/Std. @sum@
```

Es ist auch die Trennung zwischen Außen- und Innendienst möglich:

```
Außendienst: 
@ads@ Stunden (@b@) à @gh@ €/Std. @sum@ 
Innendienst: 
@ids@ Stunden (@b@) à @gh@ €/Std. @sum@
```


Statt @s@ bzw. @Std@ ist dann @ads@/@ids@ bzw. @adStd@/@idStd@ zu verwenden.


### Kilometer-Summe

| Variablen-Name | Bedeutung                            |
| -------------- | ------------------------------------ |
| @km@           | Summe der Kilometer                  |

**Beispiel**

```
@s@ @Art@dienststunden (@b@) à @gh@ €/Std. @sum@ 
```


### Kilometer-Liste

| Variablen-Name | Bedeutung                            |
| -------------- | ------------------------------------ |
@kmliste@ $(KM_hoh.)|einzelne Auflistung aller Stunden

**Beispiel**

```
Fahrten
@kmliste@ $(FahrtGB)
```

Ergibt im Text folgende Ausgabe
```
  6 km * 0,45 €         2,70 €
 10 km * 0,45 €        10,00 €
120 km * 0,45 €       100,00 €
```

### Material

| Variablen-Name | *    | Teilsumme | Währung       | Beispiel                            |
| -------------- | ---- | --------- | ------------- | ----------------------------------- |
| @mat@          | *    | -         | Systemwährung | 2 Messingbolzen * 2,00 EUR          |
| @matsum@       | *    | ja        | Systemwährung | 2 Messingbolzen * 2,00 EUR 4,00     |

**Beispiel:**

```
Materialien: 
@MatSum@
```

wird dann in die Rechnung folgendermaßen eingesetzt:

```
Materialien: 
15 Steine * 3,50 € 52,50 € 
15 Plastikkegel * 0,25 € 3,75 € 
20 Holzpflöcke * 1,25 € 25,00 € 
5 Rohre * 1,50 € 7,50 € 
5 Kunststoffmarken * 1,00 € 5,00 €
```

Teilsummen über die zusätzliche @sum@ Variable sind bei Materialien nicht möglich. Es muss die entsprechende Variable gewählt werden.


## Sonstiges


### landesspezifische Dateien

Die Vorgabe welche Landesgebührenordnungen angezeigt werden erfolgt durch Dateien mit dem Dateinamen .IDX (z.B. NW.IDX) in dem Ordner "Gebührenordnungen" (Standardspeicherort = ..\Geosoft\Georg .net\Daten\cfg\Gebührenordnungen). Das muss mit der Kennzeichnung aus der Gemarkungsverwaltung (Strg+G) übereinstimmen! 
Liegt eine .IDX Datei für ein Land vor, stehen innerhalb von GEORG.NET die Textbausteine und Vorlagen für diese Land zur Verfügung.

Des weiteren wird die .IDX Datei benötigt, um die verschiedenen Gebührenordnungen eines Landes in chronologischer Reihenfolge aufzulisten. 
Die .IDX Dateien sind wie folgt aufgebaut:

**laufende NR, Bezeichnung, Währung, gültig ab, GBO ID**

| Bezeichnung     | Bedeutung                                |
| --------------- | ---------------------------------------- |
| laufende Nummer | Mit 1 beginnende, fortlaufende Nummer    |
| Bezeichnung     | Kurzbezeichnung der Gebührenordnung unter der diese im GEORG.NET z.B. beim Schreiben einer G/R/A aufgelistet wird. |
| Währung         | z.Zt. immer mit Euro belegt!             |
| gültig ab       | GEORG.NET schlägt Ihnen beim Schreiben von G/R/A abhängig vom Auftragsfeld „Auftrag vom“ die Gebührenordnung vor, welche in Ihrem Land zu Zeitpunkt der Auftragsvergabe gültig war. Damit dieses geschehen kann muss in der .IDX Datei ein Datum eingetragen werden, ab wann diese Gebührenordnung in Kraft getreten ist. |
| gültig ab       | GEORG schlägt Ihnen beim Schreiben von G/R/A abhängig vom Auftragsfeld „Auftrag vom“ die Gebührenordnung vor, welche in Ihrem Land zu Zeitpunkt der Auftragsvergabe gültig war. Damit dieses geschehen kann muss in der .IDX Datei ein Datum eingetragen werden |
| GBO ID          | Eindeutige Bezeichnung einer Gebührenordnung (z.B. NW2002) welche eine Zuweisung von Textbaustein(en) zu einer bestimmten Gebührenordnung zulässt. |

Beispiel einer IDX-Datei

```
1,Gebührenordnung bis 11/96,Euro,01.01.1993,NW1993
2,Gebührenordnung ab 11/96,Euro,01.11.1996,NW1996
3,Gebührenordnung ab 1/02,Euro,07.02.2002,NW2002
```
 

### Zwischensummen bilden

Mit speziellen Textbausteinen können Sie Zwischensummen für die Rechnungen generieren.

Erstellen Sie dazu Textbausteine deren Bezeichnungen mit folgenden Zeichen beginnen:

| **Zeichen** | **Bedeutung**                            |
| ----------- | ---------------------------------------- |
| !!          | **Komponentensumme (!!)**Summiert alle Rechnungsposten oberhalb der Komponentensumme bis zum Anfang oder bis zu einer Komponentensumme (!!), sofern vorhanden. |
| !!!         | **Komponentensumme (!!!)**Summiert alle Rechnungsposten oberhalb der Komponentensumme bis zum Anfang oder bis zu einer Komponentensumme (!! / !!!), sofern vorhanden.**Wichtig:** Die Komponentensumme (!!!) wird von folgenden Komponentensummen (!!) nicht als "Bremse" erkannt. |
| !0          | **Summe am Ende der Seite / Übertrag**Wird dieses Summen-Textbaustein zweimal aufeinanderfolgend in eine Rechnung eingefügt, fügt GEORG.NET beim Drucken einen manuellen Seitenumbruch ein. Der erste Baustein bildet dann die "Summe am Ende der Seite", der nächste den "Übertrag". |
| !2          | **Gesamte Zwischensumme**Summation aller Rechnungsposten oberhalb der Zwischensumme (außer Komponenten- oder Zwischensummen) |

 

**Beispiel**

Folgendes Beispiel zeigt, wie sich die unterschiedlichen Zwischensummen-Textbausteine in einer Rechnung verhalten.
![Zwischensummen](https://raw.githubusercontent.com/GEOSOFT-Vermessungssysteme/GEORG-Handbuch/main/grafiken/textbausteine/zwischensummen_definition.jpg)
 

### spezielle Überschriften

Es gibt die Möglichkeit über gewisse Textelemente in der Bezeichnung die Funktionsweise eines Textbausteins zu beeinflussen.
Nachfolgend sehen Sie alle möglichen Textelemente aufgelistet.

| **Textelement**  | **Bedeutung**                            |
| ---------------- | ---------------------------------------- |
| [ABZUG]          | Der Betrag des Textbausteins wird als Abzug berechnet und von der Rechnungssumme subtrahiert. |
| [OHNEDLG]        | Bei Textbausteinen des Typs "Einfach" besteht die Möglichkeit, den Textbaustein mit den eingetragenenen Defaultwerten zu berechnen, ohne dies explizit in dem Dialog zu bestätigen. Diese Art der Berechnung funktioniert allerdings nur mit Zeilen der Typen "Prozentberechnung", sowie "Multiplikation". |
| [OHNEBERECHNUNG] | Der Textbaustein wird zwar berechnet, allerdings mit dem Betrag 0,00 EUR ausgegeben und somit nicht zum Rechnungsbetrag addiert.Dies ist vor allem sinnvoll, wenn hierdrin Werte berechnet werden, die in folgenden Textbausteinen benötigt werden. |
| [M]              | Durch den Indikator [M] werden Textbausteine für EP-/GP-Rechnungen gekennzeichnet. |

 

**Beispiel-Bezeichnung:**

```
Rabatt [ABZUG]
```
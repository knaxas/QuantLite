# QuantLite – Market Intelligence

**QuantLite ist eine kostenlose Web-App, mit der du Aktien beobachtest, Nachrichten auswertest und
dein Depot im Blick behältst.** Sie läuft im Browser auf Computer und Handy, ohne Anmeldung und
ohne Installation.

### [→ QuantLite öffnen](https://knaxas.github.io/QuantLite/)

## Was kann QuantLite?

- **Watchlist:** Aktien per Name oder Ticker hinzufügen und ihre Kurse verfolgen. DAX, S&P 500,
  Nasdaq und Bitcoin siehst du immer auf einen Blick.
- **Charts:** Kursverläufe von einem Tag bis fünf Jahre, als Linie, als Kerzen oder in der
  TradingView-Ansicht.
- **Prognose:** QuantLite wertet deutsche und englische Nachrichten zu einer Aktie aus, fasst die
  Stimmung zusammen und schätzt ein Kursziel für die nächsten sechs Monate.
- **Trends und Potenzial:** die meistgehandelten Aktien, die Gewinner und Verlierer des Tages und
  eine Rangliste der Aktien mit dem größten geschätzten Kursplus.
- **Virtuelles Depot:** Trag deine Aktien, ETFs und Kryptowerte ein oder importiere sie als CSV aus
  Trade Republic. Du siehst Wert, Gewinn oder Verlust und Aufteilung in Euro, dazu Hinweise,
  etwa auf Klumpenrisiken.
- **Kursalarme:** Auf Wunsch bekommst du eine Push-Nachricht, wenn eine Aktie deinen Wunschpreis
  erreicht oder sich an einem Tag um mindestens 5 % bewegt, auch bei geschlossener App.

QuantLite zeigt nur Informationen an. Kaufen oder verkaufen kannst du damit nichts.

## So legst du los

1. [QuantLite öffnen](https://knaxas.github.io/QuantLite/).
2. Oben im Suchfeld eine Aktie eingeben, zum Beispiel „Rheinmetall“ oder „AAPL“.
3. Die Aktie auswählen und auf **Prognose erstellen** tippen.
4. Optional: Unter **Depot** eigene Positionen eintragen oder importieren.

### Als App auf dem Handy

- **iPhone (Safari):** Teilen-Symbol → *Zum Home-Bildschirm*
- **Android (Chrome):** Menü ⋮ → *App installieren* oder *Zum Startbildschirm hinzufügen*

Kursalarme schaltest du über das Zahnrad ein. Auf dem iPhone brauchst du dafür iOS 16.4 oder neuer
und musst QuantLite vom Home-Bildschirm aus öffnen.

## Wie entsteht die Prognose?

1. **Nachrichten bewerten:** Ein Wörterbuch mit Finanzbegriffen stuft Artikel als positiv, negativ
   oder neutral ein. „Gewinnwarnung“ zählt zum Beispiel stark negativ.
2. **Kursziel schätzen:** Das Modell verbindet die durchschnittliche Marktentwicklung mit dem
   bisherigen Trend der Aktie und der Nachrichtenlage. Dazu zeigt es eine Spanne, die sich nach den
   Kursschwankungen richtet.

**Wie gut ist das?** Im Test mit 24 Aktien über 8 Jahre (1.888 Prognosen) stimmte die Richtung in
64 % der Fälle, und der Kurs lag in 69 % der Fälle innerhalb der Spanne. Etwa jede dritte Prognose
lag also daneben. Verlass dich bei Geldentscheidungen nicht darauf.

## Was passiert mit meinen Daten?

- Es gibt kein Benutzerkonto. Watchlist und Depot werden in deinem Browser gespeichert. Löschst du
  dort die Websitedaten, sind sie weg.
- Kurse und Nachrichten ruft die App über einen Zwischenserver ab. Er erfährt dabei, welche Aktien
  abgefragt werden.
- Nur wenn du Push einschaltest, werden deine Kursalarme und die Aktienkürzel aus Watchlist und
  Depot auf dem Server gespeichert. Stückzahlen und Kaufpreise gehören nicht dazu.

Kursdaten stammen von Yahoo Finance, Nachrichten von Bing News, die zusätzliche Chart-Ansicht von
TradingView.

## Aktien teilen

Jede Aktie hat eine eigene Adresse, die du verschicken oder als Lesezeichen speichern kannst, zum
Beispiel [`…/aktie/rheinmetall`](https://knaxas.github.io/QuantLite/aktie/rheinmetall) oder
[`…/watchlist/nvda`](https://knaxas.github.io/QuantLite/watchlist/nvda).

## Selbst hosten oder mitentwickeln

QuantLite besteht aus HTML, CSS und JavaScript, ohne Framework und ohne API-Schlüssel. Einrichtung,
Projektstruktur und Modelldetails stehen in [ENTWICKLUNG.md](ENTWICKLUNG.md).

---

> **Hinweis:** Alle Daten, Sentiment-Analysen und Prognosen dienen ausschließlich
> Informations- und Demonstrationszwecken und stellen keine Anlageberatung dar.

# Die sechs Schritte

Kopiere die Prompts einen nach dem anderen in Claude. Was in eckigen Klammern steht, füllst du für deinen Ablauf aus.

## 1. Plan

```
Ich möchte in n8n den Ablauf „[Name]“ bauen.
Nutzen. [wofür]
Auslöser. [was startet ihn]
Schritte
1. [Schritt]
2. [Schritt]
KI-Schritt. [was die KI macht]
Ergebnis. [was am Ende herauskommt]

Bitte baue noch nichts. Lies zuerst die passenden n8n-Skills und prüfe die Knoten über den n8n-Konnektor. Schreib
mir dann einen Plan mit Auslöser, Knoten in der Reihenfolge, Datenquellen, den Zugangsdaten, die ich selbst anlegen
muss, und den Sonderfällen. Stell mir Rückfragen, wenn etwas unklar ist. Leg den fertigen Plan als Datei im Ordner
plaene ab.
```

## 2. Freigabe

```
Der Plan passt, mit diesen Änderungen
[deine Änderungen]
Fass den finalen Plan in fünf Sätzen zusammen und warte auf mein Ja.
```

## 3. Bauen in kleinen Schritten

```
Bau den Workflow jetzt in kleinen Schritten. Zuerst nur den Auslöser und den ersten Knoten, dann validieren und mir
sagen, was du geprüft hast. Erst danach kommt der nächste Schritt. Mails an mich selbst darf der Ablauf direkt schicken, was an andere geht, legst du als Entwurf an.
```

## 4. Testen

```
Teste den Workflow mit Beispieldaten. Schreib mir vorher in einer Tabelle, was du erwartest, und danach, was
herauskam. Jede Abweichung ist ein Befund, den du behebst und noch einmal testest.
```

## 5. Absichern

```
Prüf den Workflow auf Fehlerfälle. Was passiert, wenn eine Quelle leer ist oder ein Dienst nicht antwortet? Stehen
Zugangsdaten nur als Credential drin und nirgends im Text? Erklären Notizen im Workflow, warum er so gebaut ist?
```

## 6. Veröffentlichen

```
Fass zusammen, was der Workflow tut und was er nicht tut. Frag mich dann, ob du ihn veröffentlichen sollst, und
veröffentliche erst nach meinem Ja. Leg danach eine Sicherung im Ordner sicherungen ab.
```

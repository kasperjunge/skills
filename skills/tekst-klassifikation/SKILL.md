---
name: tekst-klassifikation
description: Et præcist begrebsapparat og en syntaks til at definere annotering og klassifikation af tekst (Dokument, Stykke, Relation, Klasse, Klassetype, Annoteringsskema). Brug den, når en annoterings- eller klassifikationsopgave på tekst skal defineres, beskrives eller diskuteres.
---

# Klassifikation af tekst

Et Annoteringsskema beskriver præcist, hvad der skal annoteres i et sæt Dokumenter. Det består af Enheder, der hver får en Klassetype og en liste af Klasser.

## Begreber

**Dokument**
Det input, der annoteres, fx en artikel, en e-mail eller en sætning.

**Stykke**
En sammenhængende del af et Dokument, angivet ved en start- og en slutposition. Kaldes også span, entity eller extraction.

**Relation**
En forbindelse mellem to Enheder. Begge ender er Dokumenter, eller begge ender er Stykker i samme Dokument. En Relation er enten rettet (fra den ene til den anden) eller urettet (gælder begge veje).

**Enhed**
Det, der får en Klasse: et Dokument, et Stykke eller en Relation.

**Klasse**
En navngivet værdi fra en fast, foruddefineret liste, fx Person, Sted eller Spam. Et klassenavn må kun bruges én gang i et Annoteringsskema.

**Klassetype**
Reglen for, hvor mange Klasser der findes, og hvor mange en Enhed kan få:
- **Binær**: der findes én Klasse, og Enheden har den eller har den ikke.
- **Multi-class**: der findes to eller flere Klasser, og Enheden får præcis én.
- **Multi-label**: der findes to eller flere Klasser, og Enheden får nul, én eller flere.

**Annoteringsskema**
Den fulde definition af, hvad annotatorerne skal markere. Det skrives, før annoteringen begynder, og består af en liste af linjer. Hver linje angiver en Enhed, dens Klassetype og dens Klasser.

## Syntaks

```
enhed: klassetype [klasse, klasse, ...]
```

En Relation angiver sine endepunkter i parentes. `→` er rettet, og `↔` er urettet:

```
relation(stykke → stykke): klassetype [klasse, ...]
relation(dokument ↔ dokument): klassetype [klasse, ...]
```

Et endepunkt kan også være en Klasse. Så må Relationen kun gå mellem Enheder med den Klasse:

```
relation(Person → Sted): klassetype [klasse, ...]
```

## Eksempler

```
Spamfilter
  dokument: binær [spam]

Sentiment
  dokument: multi-class [positiv, negativ]

Emne
  dokument: multi-class [sport, politik, kultur]

Tags
  dokument: multi-label [økonomi, klima, teknologi]

Citater
  stykke: binær [citat]

Navne
  stykke: multi-class [Person, Sted, Organisation]

Navne og forbindelser
  stykke: multi-class [Person, Sted, Organisation]
  relation(Person → Sted): multi-class [bor i, født i]
  relation(Person → Organisation): multi-class [ansat i, ejer]
  relation(Person ↔ Person): binær [gift med]

Dubletter
  relation(dokument ↔ dokument): binær [dublet]
```

## Bemærkninger

- Dokumenter er givet. Stykker og Relationer findes af annotatoren.
- For Stykker og Relationer betyder binær, at Enheden findes. Et Stykke, der ikke er et citat, markeres ikke.

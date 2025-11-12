# Oppgave

Dette er en oppgave for å se litt inn i HTML og CSS, la oss begynne!

## HTML delen.

Først lag en mappe med hva som helst navn du vil, bare pass på at den ikke er brukt før.

Lag en fil inni mappen med navn: "index.html" (VIKTIG)

du vil nesten alltid starte html filer med denne teksten

```
<!DOCTYPE html>
<html lang="no">
```

Neste vil du legge til tittel osv, legg inn dette:

```
<head>
  <meta charset="UTF-8"> - Dette er hvilken normale språks bokstaver du bruker, som kinesisk engelsk osv.
  <title>Min første nettside</title> Dette er tittelen på nettsiden 
  <link rel="stylesheet" href="style.css"> Dette refererer til ett dokument vi skal legge in senere
</head>
```

Nå er vi klare til å begynne med bodyen, som består av: 

```
<body>
  <h1>Hei, verden!</h1> 
  <p>Dette er min første nettside.</p>
</body>
```

Så slutter du dokumentet med en ```</html>```

## CSS Delen

Nå er vi klare til å begynne med css, som er design-delen på de fleste nettsider.

For å starte lager du en fil i samme mappe som "index.html" filen. gi denne navn: "style.css" (VIKTIG)

For å starte en css fil, legg til en bakgrunnsfarge:

```
body {
  background-color: lightblue; (kan være hva som helst)
}
```

Gjør dette også for h1 delen vi lagde før, slik:

```
h1 {
  color: darkblue;
  text-align: center;
}
```

Nå burde du være ferdig, vis resultatet til han på stasjonen din. 

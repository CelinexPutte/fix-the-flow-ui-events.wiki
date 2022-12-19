**Actie**

Als je op de link klikt, verplaatst het woord een stuk naar beneden. Zodra je er weer op klikt, springt deze terug naar boven.

**Schets**

<img src=https://user-images.githubusercontent.com/112859814/208379842-cfcb81b9-a865-44b4-b760-443f13651b59.jpg alt='' width=50%>

**Werking**

De eventListner die ik heb gebruikt is `click`. De functie die is gebruikt is de `toggle` functie. Hierdoor wordt de aangesproken class geactiveerd en gedeactiveerd als er op de link geklikt wordt.

De volgende css code heb ik gebruikt:

```
a:nth-of-type(8) {
  transition: 1s;
}

.move {
  transform: translateY(20rem);
}
```
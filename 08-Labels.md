**Actie**

Als je over de link beweegt met je muis, schud het woord een beetje heen en weer.

**Schets**

<img src=https://user-images.githubusercontent.com/112859814/208384297-90b30494-fee5-4573-b78b-09a9f24b2ea1.jpg alt='' width=50%>

**Werking**

De eventListners die ik heb gebruikt zijn `mouseover` en `animationend`. De functie die is gebruikt is de `toggle` functie. Hierdoor wordt de aangesproken class geactiveerd als de muis over de link beweegt en weer uitgeschakeld als de animatie klaar is. In de class heb ik `rotate` gebruikt om het woord te laten schudden.

De volgende css code heb ik geschreven:

```
.shake {
  animation-name: shake;
  animation-duration: 1.5s;
  animation-iteration-count: 1;
}

@keyframes shake {
  0% {
    rotate: 0deg;
  }
  25% {
    rotate: 15deg;
  }
  50% {
    rotate: -15deg;
  }
  75% {
    rotate: 7deg;
  }
  100% {
    rotate: 0deg;
  }
}
```
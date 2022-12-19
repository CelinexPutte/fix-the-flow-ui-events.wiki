**Actie**

Als je over de link beweegt met je muis, maakt het woord een sprongetje.

**Schets**

<img src=https://user-images.githubusercontent.com/112859814/208397257-2aefab85-a645-4a8f-a078-c991ad20320d.jpg alt='' width=50%>

**Werking**

De eventListners die ik heb gebruikt zijn `mouseover` en `animationend`. De functie die is gebruikt is de `toggle` functie. Hierdoor wordt de aangesproken class geactiveerd als de muis over de link beweegt en weer uitgeschakeld als de animatie afgelopen is. In de class heb ik `translateY` en `scale` gebruikt.

Hier de css die ik heb geschreven:

```
.jumping {
  animation-name: jumping;
  animation-duration: 1.5s;
  animation-iteration-count: 1;
}

@keyframes jumping {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  20% {
    transform: scale(1.1, 0.9) translateY(0);
  }
  40% {
    transform: scale(0.9, 1.1) translateY(-3rem);
  }
  60% {
    transform: scale(1.05, 0.95) translateY(0);
  }
  80% {
    transform: scale(1, 1);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }
}
```
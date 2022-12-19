**Actie**

Als je op de link klikt, bungelt het woord aan 1 punt en gaat vervolgens weer terug.

**Schets**

<img src=https://user-images.githubusercontent.com/112859814/208398009-108a7384-6429-4097-826e-3d8099138227.jpg alt='' width=50%>

**Werking**

De eventListners die ik heb gebruikt zijn `click` en `animationend`. De functie die is gebruikt is de `toggle` functie. Hierdoor wordt de aangesproken class geactiveerd als je op de link klikt en weer uitgeschakeld als de animatie afgelopen is. Door te spelen met `translateX`, `translateY` en `rotate` heb ik dit voor elkaar gekregen.

Dit is de css die ik heb geschreven:

```
.hang {
  animation-name: hang;
  animation-duration: 5s;
  animation-iteration-count: 1;
}

@keyframes hang {
  0% {
    transform: translateY(0);
  }
  25%{
    transform: translateX(2.8rem) translateY(2.5rem);
    rotate: 110deg;
  }
  40%{
    transform: translateX(2rem) translateY(2rem);
    rotate: 80deg;
  }
  50%{
    transform: translateX(2.2rem) translateY(2.2rem);
    rotate: 90deg;
  }
  100% {
    transform: translateX(0) translateY(0);
  }
}
```
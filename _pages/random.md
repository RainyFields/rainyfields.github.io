---
layout: page
title: Random
permalink: /random/
---

Name
----
My Chinese name is [雷][Lei][晓][Xiao][璇][xuan]. In Chinese convention, we write family names before given names, so it reads as Lei Xiao-xuan.

[Lei]: https://zh.wikipedia.org/zh-hans/%E9%9B%B7
[Xiao]: https://zh.wikipedia.org/wiki/%E6%9B%89
[xuan]: https://en.wiktionary.org/wiki/%E7%92%87

Resources for Neural-AI enthusiasts
----

Flower journal [❤️](https://kiddozhu.github.io/)
----

click a marker to see the photo 🌸


<div id="map" style="height: 500px; width: 100%; margin-top: 1em; background: #eee;"></div>

{% raw %}<script>
document.addEventListener("DOMContentLoaded", function () {
  var map = L.map('map').setView([20, 0], 2);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© OpenStreetMap contributors',
    maxZoom: 18
  }).addTo(map);

  var flowerData = [
    {
      "name": "Sunflowers",
      "lat": 45.519691413513854,
      "lon": -73.58663216184196,
      "image": "/assets/flowers/sunflower_artetfleurs.jpg",
      "location": "Montreal, Canada"
    },
    {
      "name": "Meadows",
      "lat": 45.50111625846088, 
      "lon": -73.62876596605626,
      "image": "/assets/flowers/meadows_fleuristecdn.jpg",
      "location": "Montreal, Canada"
    },
    {
      "name": "March Roses",
      "lat": 45.543003197850254, 
      "lon": -73.62927454232931, 
      "image": "/assets/flowers/roses_beaugeste.jpg",
      "location": "Montreal, Canada"
    },
    {
      "name": "The beginning",
      "lat": 45.522135742938836, 
      "lon": -73.58482678698206, 
      "image": "/assets/flowers/pink_roses_leschampfleuris.jpg",
      "location": "Montreal, Canada"
    },
    {
      "name": "Sunset Splendor",
      "lat": 45.49212460707817,
      "lon": -73.58098885999632, 
      "image": "/assets/flowers/sunset_lafleurason.jpg",
      "location": "Montreal, Canada"
    },
    {
      "name": "Éclat d'amour",
      "lat": 45.506501028609904,
      "lon": -73.56842564731079, 
      "image": "/assets/flowers/damour_Marché_Aux_Fleurs.jpg",
      "location": "Montreal, Canada"
    },
     



  ];

  flowerData.forEach(function(flower) {
    var marker = L.marker([flower.lat, flower.lon]).addTo(map);
    marker.bindPopup(
      "<b>" + flower.name + "</b><br>" +
      flower.location + "<br>" +
      "<img src='" + flower.image + "' style='width:100px; border-radius:8px; margin-top:5px;'>"
    );
  });
});
</script>{% endraw %}

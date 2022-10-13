# Bouwen
## Het Begin

Tijdens het bouwen heb ik mijn idee en schets uit gaan werken in code. Dat vond ik leuk vooral gebruik maken van de grid, ik had wel moeite met zelfde layout te houden van de origineel Vini-Mini website te houden.


## 1st Pagina

Begonnen met een header/nav, voor dat heb ik een (ul) gebruikt. Daarna heb ik drie buttons gemaakt en een mooie style gegeven.


## 2de Pagina - Process

Daar heb ik een grid voor gebruikt; <br> 
```
.grid {
  display: grid;
  gap: 15px;
  grid-template-columns:1fr 1fr 1fr;
  grid-template-rows: 1fr 1fr 1fr;
  grid-template-areas: 
  "box1 box2 box3"
  "box1 box5 box4"
  ". . .";
}
```
In Box1 en 2 alleen maar tekst maar Box3 heb ik een mooie design gemaakt met behulp van een ul/li hieronder zie je stukje code die ik heb gebruikt. <br>
```
.reminder ul {
  list-style-type: none;
  font-size: 14px;
  background-color: white;
  padding: 15px 20px 20px;
  margin-bottom: 15px;
  display: block;
  }

.reminder li{
  border-left: 5px solid #72afa6;
  padding-left: 10px;
  padding-bottom: 2px;
  margin-bottom: 14px;
}

.reminder p {
  margin-top: 0;
  margin-bottom: 0;
  color: #666;
  font-size: 13px;
}
```

### Resultaat


![image](https://user-images.githubusercontent.com/112857932/195596017-cccd5591-052a-40ee-8401-6a8144e5a494.png)


In Box4 heb ik een chatbox gebouwd daar ben ik wel trots op, voor de duidelijkheid ik heb alleen html/css gebruikt. <br>
Hieronder een foto van het resultaat. 
<br>
![image](https://user-images.githubusercontent.com/112857932/195597531-3ae6d57b-4137-491e-bf9e-93ec86c4f429.png)

## 3de Pagina -kalender

Deze kalender heb ik van een andere website gepakt.





 

 


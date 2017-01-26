## Comment interagir en JavaScript avec ma page HTML et une application Livemap

L'objet ouvert `ExternalInterface` des livemaps permet de prendre le contrôle par une page client de [certaines fonctionnalités des livemaps](#publics_methods).

Pour ce faire les livemaps doivent être [initialisées en JavaScript pur](#init_native_javascript) et non via une iframe ou une balise script.

L'objet `ExternalInterface` permet également aux utilisateurs un accès à [certains événements notifiant des changements au sein des Livemaps](#events), comme un clic sur un pinpoint ou l'ouverture d'une liste.

### Sommaire

1. [Initialisation d'une livemap](#init_native_javascript)
2. [Écouter/Supprimer des événements provenant d'une instance d'une Livemap](#externals_listeners)
3. [Événements d'écoute d'une carte](#events)
4. [Méthode ouverte d'une livemap](#publics_methods)
5. [Exemple d'un Pinpoint Object](#pinpoint_object)

<a name="init_native_javascript"></a>
### 1. Initialisation d'une livemap

La méthode `createLivemap` de l'objet global 'W' permet d'initialiser une nouvelle carte en JavaScript

```javascript
<html>
  <head>
    <script type="text/javascript" src="//livemap.getwemap.com/js/livemap.min.js"></script>
  </head>
  <body>

    ...

    <script type="text/javascript">
      // <![CDATA[
      var livemapHasBeenInitialized = wemap.v1.getExternalInterface(function(instance) {
          // fired when map instance is ready to interact
          // store here a reference af a Livemap's ExternalInterface
          window.livemap = instance;
          window.livemap.addEventListener('mapUpdate', function(pinpoint, collection) {
              console.log('on livemap update', arguments);
          });
          window.livemap.addEventListener('pinpointClick', function(pinpoint, collection) {
              console.log('on livemap pinpoint click', arguments);
          });
      });
      // ]]>
    </script>

    ...

  </body>
</html>
```

<a name="externals_listeners"></a>
### 2. Écouter/Supprimer des événements provenant d'une instance d'une Livemap

#### 2.1. addEventListener

La méthode `addEventListener` permet de s'abonner à certains événements émanant (paramètre [eventName](#events)) d'une instance d'une livemap

```javascript
livemapInstance.addEventListener(eventName <String>, callbackListener <Function>);
```

#### 2.2. removeEventListener

La méthode `removeEventListener` permet de se désabonner des événements émanant d'une instance d'une livemap

```javascript
livemapInstance.removeEventListener(eventName <String>, callbackListener <Function>);
```

<a name="events" />
### 3. Événements d'écoute d'une carte

**mapReady**

```javascript
livemapInstance.addEventListener('mapReady', function __callback__ (){});
```
Événements propagés lorsque les premiers pinpoints d'une carte ont été chargés

**mapUpdate**

```javascript
livemapInstance.addEventListener('mapUpdate', function __callback__ (){});
```
Événements propagés lorsqu'une nouvelle pile de pinpoints d'une carte ont été chargés

**pinpointClick**

```javascript
livemapInstance.addEventListener('pinpointClick', function __callback__ (){});
```
Événements propagés lorsque le visiteur d'une carte clique sur un pinpoint

<a name="publics_methods"></a>
### 4. Méthode ouverte d'une livemap

**Afficher les points d'intérêts (pinpoints) autour de moi**

```javascript
// Retourne une liste de PinpointObject
livemapInstance.aroundMe();
```

[page d'exemple](https://github.com/wemap/welcome/blob/master/examples/external_interface/around_me.html)

**Centrer la carte sur une position spécifique**

```javascript
livemapInstance.centerTo(latlng <Array>, zoom <Number>);
```

**Obtenir la position du centre de la carte en cours d'affichage**

```javascript
// Retourne un objet de coordonées
livemapInstance.getCenter();
// Exemple:
// var coords = livemapInstance.getCenter();
// console.log(coords);
// output: {latitude: 1.451, longitude: 1.456}
```

**Obtenir l'objet pinpoint le plus proche d'une position**

```javascript
// Retourne un array de PinpoinObject
livemapInstance.getNearestPinpoint(center <Array>);
```

**Affecter un zoom sur la carte en prenant le centre en cours**

```javascript
livemapInstance.setZoom(zoom <Number>);
```

<a name="pinpoint_object"></a>
### 5. Exemple d'un Pinpoint Object

**PinpointObject**
```javascript
var obj = {
  id: ,
  name: ,
  address: ,
  description: ,
  latitude: ,
  longitude: ,
  updated: ,
  created: ,
  distanceFromCenter:
};
```

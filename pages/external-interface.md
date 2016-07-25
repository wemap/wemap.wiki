# External Interface

> How to interact with a Livemap application from my HTML page

L'objet ouvert `ExternalInterface` des livemaps permet de prendre le contrôle par une page client de certaines fonctionnalités des livemaps.

Pour se faire les livemaps doivent être [initialisées en JavaScript pur](#init_native_javascript) et non via une iframe ou une balise script.

L'objet `ExternalInterface` permet également aux utilisateurs un accès à [certains événements notifiant des changements au sein des Livemaps](#events), comme un clic sur un pinpoint ou l'ouverture d'une liste.

## Sommaire

- Initialisation d'une livemap
- Ecouter/Supprimer des événements provenant d'une instance d'une Livemap
- Evénements d'écoute d'une carte
- Méthode ouverte d'une livemap

<a name="init_native_javascript"></a>
### Initialisation d'une livemap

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
      var livemapOptions = {
        // required options
        emmid: 'xxxx',
        token: 'xxxxxxxxxxxxx.xxxx',
        container: document.querySelector('#<wemap_html_instance_id>'),
        // others option keys/values pair
        ...
      },
      livemapInstance = W.createLivemap(livemapOptions);
      // ]]>
    </script>

    ...

  </body>
</html>
```

<a name="external_listeners"></a>
### Ecouter/Supprimer des événements provenant d'une instance d'une Livemap

##### addEventListener

La méthode `addEventListener` permet de s'abonner à certains événements émanants (paramètre [eventName](#events)) d'une instance d'une livemap

```javascript
livemap.addEventListener(eventName <String>, callbackListener <Function>);
```

##### removeEventListener

La méthode `removeEventListener` permet de se désabonner des événements émanants d'une instance d'une livemap

```javascript
livemap.removeEventListener(eventName <String>, callbackListener <Function>);
```

<a name="events" />
### Evénements

`mapReady`

Evénements propagé lorsque les premiers pinpoints d'une carte ont été chargés

`mapUpdate`

Evénements propagé lorsque une nouvelle pile de pinpoints d'une carte ont été chargés

`pinpointClick`

Evénements propagé lorsque le visiteur d'une carte clique sur un pinpoint

### Méthode ouverte d'une livemap

**Afficher les points d'intérêts (pinpoints) autour de moi**

```javascript
livemap.aroundMe();
```

[page d'exemple](https://github.com/wemap/welcome/blob/master/examples/external_interface/around_me.html)

**Centrer la carte sur une position spécifique**

```javascript
livemap.centerTo(latlng <Array>, zoom <Number>);
```

**Obtenir le position du centre de la carte en cours d'affichage**

```javascript
livemap.getCenter();
```

**Obtenir un objet pinpoint le plus proche d'une position**

```javascript
livemap.getNearestPinpoint(center <Array>);
```

**Affecte un zoom sur la carte en prenant le centre en cours**

```javascript
livemap.setZoom(zoom <Number>);
```

# External Interface

> How to interact with a Livemap application from my HTML page

L'objet ouvert `ExternalInterface` des livemaps permet de prendre le contrôle par une page client de certaines fonctionnalités des livemaps.

Pour se faire les livemaps doivent être [initialisées en JavaScript pur](#init_native_javascript) et non via une iframe ou une balise script.

L'objet `ExternalInterface` permet également aux utilisateurs un accès à [certains événements notifiant des changements](#events) au sein des Livemaps, comme un click sur un pinpoint, l'ouverture d'une liste

<a name="init_native_javascript"></a>
## Initializisation

La méthode `createLivemap` de l'objet global 'W' permet d'initialiser une nouvelle carte en JavaScript

```javascript
<script type="text/javascript">
  var livemapOptions = {
    // required options
    emmid: 'xxxx',
    token: 'xxxxxxxxxxxxx.xxxx',
    // others option keys/values pair
    ...
  },
  livemapInstance = W.createLivemap(livemapOptions);
</script>
```

<a name="external_listeners"></a>
## Ecouter des événements provenant d'une instance d'une Livemap

##### addEventListener

Use `addEventListener` method to subscribe a subject observer to a specific [livemap's event](#events)

```javascript
livemap.addEventListener(eventName <String>, callback <Function>);
```

##### removeEventListener

Use `removeEventListener` method to remove a subject observer to a specific [livemap's event](#events)

```javascript
livemap.removeEventListener(eventName <String>, callback <Function>);
```

<a name="events" />
##### Events

`mapReady`
> Dispatched when map has finished first pinpoints loading

`mapUpdate`
> Dispatched when map has loading a new set of pinpoints

`pinpointClick`
> Dispatched when user click on a pinpoint's map

## Functionnals Methods

Geolocate user on a map with a minimum of pinpoint around him

```javascript
livemap.aroundMe()
```

Centers on a specific location

```javascript
livemap.centerTo(latlng <Array>, zoom <Number>);
```

Returns the current center of the map

```javascript
livemap.getCenter();
```

Get the nearest pinpoint from a point

```javascript
livemap.getNearestPinpoint(center <Array>);
```

Zooms the map using current map's center

```javascript
livemap.setZoom(zoom <Number>);
```

## Example

```javascript
// variables declarations
var livemapInstance, livemapOptions;

/**
 * Called when a livemap has finised to load a set of pinpoints
 */
function _onLivemapReady() {
  var msg = "map is ready you can now use livemap's publics methods";
  alert(msg);
  // only works in an HTTPS context
  livemap.aroundMe();
  livemapInstance.removeEventListener('mapReady', _onLivemapReady);
}

// Livemap's specifics options
livemapOptions = {
  // required options
  emmid: 'xxxx',
  token: 'xxxxxxxxxxxxx.xxxx',
  // size in pixels or percentage
  width: '100%',
  height: '100%',
  // others option keys/values pair
  ...
};

// instanciate a new Wemap's Livemap
livemapInstance = W.createLivemap(livemapOptions);
livemapInstance.addEventListener('mapReady', _onLivemapReady);
```

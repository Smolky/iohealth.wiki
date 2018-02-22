# Requisitos
- Cordova 7.0.0
- Phonegap Plugin Push 2.1.2

# FireBase Cloud Message (FCM)
https://console.firebase.google.com

Esta es el servidor encargado de realizar el envío de notificaciones push. El tipo de notificaciones que vamos a usar se llaman _Mensajes de notificación_. Estos muestran automáticamente el mensaje a los dispositivos del usuario final en nombre de la app cliente. Estas notificaciones se pueden enviar desde una consola o bien a través de una API.

Para ello lo primero es crear un proyecto desde aquí:
https://console.firebase.google.com/

Una vez creado, obtendremos una serie de credenciales y un fichero ```google-service.json``` que situaremos en la raíz de nuestro proyecto.

# Phonegap Plugin Push
https://github.com/fechanique/cordova-plugin-fcm

Supondremos que tenemos ya Cordova instalado en nuestra máquina, ahora es necesario instalar el ```Phonegap Plugin Push```. Este plugin permite a Cordova enviar notificaciones PUSH a través de FCM. Para instalarlo es necesario ejecutar:
```cordova plugin add cordova-plugin-fcm```

Una vez hecho eso, tenemos que indicar en nuestro archivo ```config.xml``` donde se sitúa nuestro archivo ```google-service.json```

FCMPlugin.onTokenRefresh(function(token){
    alert( token );
});


```
    <platform name="android">
        <resource-file src="google-services.json" target="app/google-services.json" />
        ...
    </platform>
```

Una vez la aplicación está creada podemos probarla desde aquí:
https://cordova-plugin-fcm.appspot.com/



# Envío de notificaciones
El ENDPoint de la API es
```
https://fcm.googleapis.com/fcm/send
```

Un ejemplo en PHP sería

```php
$url = 'https://fcm.googleapis.com/fcm/send';

$fields = [
    'to' => '/topics/reminders',
    
    "notification" => [
        "title" => "Notification title",
        "body"  => "Notification body",
        "icon"  => "fcm_push_icon"
    ],
    
    'data' => [
        "message" => 'test'
    ]
];

$fields = json_encode ($fields);

$headers = [
    'Authorization: key=' . "...",
    'Content-Type: application/json'
];

$ch = curl_init ();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_POST, true);
curl_setopt ($ch, CURLOPT_HTTPHEADER, $headers);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt ($ch, CURLOPT_POSTFIELDS, $fields);

$result = curl_exec ($ch);
echo '<pre>';
echo $result;
echo '</pre>';
curl_close ($ch);
```




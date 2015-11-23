Data
====

# JSON - Objects

Les différents objets seront implémenté dans différents langages de programmations, les échange se ferons par le biais du JSON. C'est pourquoi le "pseudo-code" des objets est fait directement en JSON. De cette manière il est plus facile de respecter notre norme d'échange.

Pour se faire nous utilisond le site [json-generator](http://www.json-generator.com/), il nous permet par la meme ocasion de générer des données fictive de test.

## JSON - SensorTag Object
_Version 1.0_

	[
	  '{{repeat(0, 3)}}',
	  {
		_id: '{{objectId()}}',
		guid: '{{guid()}}',
		isActive: '{{bool()}}',
		pressure: '{{floating(0, 4000, 2, "0.00")}}',
		pressure_t: '{{floating(0, 4000, 2, "0.00")}}',
		humidity: '{{floating(0, 4000, 2, "0.00")}}',
		humidity_t: '{{floating(0, 4000, 2, "0.00")}}',
		objtemp: '{{floating(0, 4000, 2, "0.00")}}',
		accelX: '{{floating(0, 4000, 2, "0.00")}}',
		accelY: '{{floating(0, 4000, 2, "0.00")}}',
		accelZ: '{{floating(0, 4000, 2, "0.00")}}',
		gyroX: '{{floating(0, 4000, 2, "0.00")}}',
		gyroY: '{{floating(0, 4000, 2, "0.00")}}',
		gyroZ: '{{floating(0, 4000, 2, "0.00")}}',
		magX: '{{floating(0, 4000, 2, "0.00")}}',
		magY: '{{floating(0, 4000, 2, "0.00")}}',
		magZ: '{{floating(0, 4000, 2, "0.00")}}',
		light: '{{floating(0, 4000, 2, "0.00")}}',
		battery: '{{floating(0, 100, 2, "0.00")}}',
		key1: '{{integer(0, 10)}}',
		key2: '{{integer(0, 10)}}',
		reed: '{{integer(0, 10)}}',
		buzzer: '{{integer(0, 1)}}',
		LED1: '{{integer(0, 1)}}',
		LED2: '{{integer(0, 1)}}',
		Radio: '{{random("WIFI", "BLE")}}'
	  }
	]

## JSON - PI

    {
    externalURL:string
    uUID:string
    friendlyName:string
    }
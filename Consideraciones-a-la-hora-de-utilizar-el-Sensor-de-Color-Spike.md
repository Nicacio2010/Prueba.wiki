# Problemas a la hora del uso en el Modo "Color"

En el modo "Color" este te da datos menos precisos es decir puede resultar menos rápido o detectar colores erróneos, en cambio el Sensor de Color en modo "Reflection" te da datos más precisos y además en vez de devolver un valor por ejemplo color.yellow este mismo te da un valor del 0% al 100%, siendo 0% Negro y 100% Blanco. En este modo, el sensor no detecta colores específicos, sino que mide la cantidad de luz reflejada por la superficie. Por lo tanto, no hay valores específicos para cada color.

Para programar con el modo Reflection se tiene que poner esto:
`color_sensor.refelction(port:int)`.
Además si el material del color es muy reflectivo este puede detectar color Blanco, por ejemplo si el color de la superficie es Verde y la superficie del Color es muy refelctiva el Sensor va a detectar color Blanco.
Una posible solucuión para este problema es bajarle la "Intensidad" de luz del Sensor de Color.



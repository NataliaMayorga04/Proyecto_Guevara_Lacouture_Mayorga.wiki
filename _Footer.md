# Metodología página web
## Servidor web
La metodología que se uso para configurar el servidor web, el cual tiene alojada la pagina web fue empezar configurando su IPv4 la cual es 209.175.102.3/27, después el default Gateway 209.175.102.1 y el DNS Server 209.175.102.2. 

![image](https://user-images.githubusercontent.com/78441763/169729414-3a7af306-6059-44b3-b9b8-025a94ccd99d.png)

Una vez completada esta configuración lo que se hizo fue deshabilitar todos los demás servicios los cuales no fueran el http, con el fin de evitar algún tipo de error en el servidor. Finalmente dentro de la pestaña de configuración del servicio de http, editamos el archivo llamado “index.html”, personalizando así la página web a nuestro gusto. La siguiente imagen muestra la visualización final de nuestra página web.

![image](https://user-images.githubusercontent.com/78441763/169729448-007b97e6-db9a-4459-b725-9cba8de211a0.png) 

## Servidor DNS
La función de este servidor es de alguna forma traducir la ip del servidor que tiene alojada la página web, a una dirección que el ser humano pueda entender y memorizar con facilidad. Ahora bien la metodologia que utilizamos empieza de igual forma configurando la IPv4 209.175.102.2/27, default gateway 209.175.102.1 y en DNS server se puso su misma dirección ip ya que este servidor es el que va a funcionar como servidor DNS. 

![image](https://user-images.githubusercontent.com/78441763/169729470-ca29493f-dbf8-4eac-b0d3-5d22ec28f356.png)

Luego se apagaron todos los servicios que no fueran el servicio de DNS para evitar culaquier tipo de error. Finalmente, se agrego como nombre a el DNS de la pagina web el cual es “se_ma_na.net” al cual se le asigno la ip del servidor en el cual la pagina web está alojada.

![image](https://user-images.githubusercontent.com/78441763/169729481-9d36f519-331e-4f27-b221-d8a5388d0ad2.png)
 
## Configuración de los PC de la red CAMPUS
La configuración de estos PC fue bastante sencilla, ya que, estos PC usan el protocolo DHCP el cual asigna automáticamente la ip, mascara de subred, default Gateway y servidor DNS. Por lo tanto únicamente se tuvo que añadir la ip 209.175.102.2  al servidor que proporciona el servicio DHCP, esta ip es la del servidor el cual da el servicio de DNS.

![image](https://user-images.githubusercontent.com/78441763/169729495-fe4d8278-c3ef-4fb2-8d6f-a17346167d75.png)
 
## Configuración de dispositivos de la red MI CASA INTELIGENTE
Para configurar estos dispositivos también se uso el protocolo DHCP proporcionado por el router ISP el cual le asigna la ip, mascara de subred, default Gateway y DNS server a el home Gateway el cual proporciona este mismo protocolo DHCP a todos los dispositivos conectados a este, en este caso le proporciono estos datos al pc, smartphone y a la laptop los cuales permiten tener una conexión exitosa con los servidores web y DNS.

![image](https://user-images.githubusercontent.com/78441763/169729508-3448f893-af01-413f-a936-9f2a88b618be.png)

Welcome to the Laboratorio-3 wiki!

# _**INTEGRANTES**_

Andres Felipe Lanza Torres

Maria Camila Sanabria Celis

Juan Pablo Mateus Pardo

# _**LINK VIDEO**_

[Video Laboratorio #3](https://unisabanaedu-my.sharepoint.com/personal/andreslato_unisabana_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fandreslato%5Funisabana%5Fedu%5Fco%2FDocuments%2FRecordings%2FLlamada%20con%20Juan%20y%201%20m%C3%A1s%2D20221014%5F202828%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4&ga=1)

# _**PROCEDIMIENTO**_

Para la preparación del labotorio#3 fue necesario utilizar la topología de red empleada en el workshop #4 realizada en el corte 2, como siguiente paso se procede a realizar el cableado estructurado en la sala de redes. Una vez montado todo esto se comienza a plantear la división de red, mediante su máscara de subred y su cantidad de usuarios requeridos que en este caso son de 254 usuarios. 

![image](https://user-images.githubusercontent.com/78219039/195966167-10763313-69cd-41a3-b83c-2829468e2f89.png)


Posteriormente se le asigna a cada dispositivo su IP correspondiente a su VLAN.

![image](https://user-images.githubusercontent.com/78219039/195966173-a798cde1-48dc-4cf9-bdc6-c8c2d9ffa6bc.png)


La configuración básica de los routers y de los switches hechas mediante los comandos dados en clase fue el paso siguiente de este laboratorio, después se le asigna el IP a cada interfaz de red. Por último, se hace la verificación del paso mencionado anteriormente.

# _**PREGUNTAS DEL LABORATORIO**_

¿Qué comando TCP/IP debe utilizar para la verificación de las asignaciones de direcciones IP?

![image](https://user-images.githubusercontent.com/78219039/195966071-5b46f17a-bdca-4f80-98bc-1191c7d502b6.png)

¿Qué comando Cisco debe utilizar para la verificación de la creación y configuración de las VLANS?

![image](https://user-images.githubusercontent.com/78219039/195966076-6b7beb46-d4db-43fc-9a2c-823f9a0e38cb.png)

¿En qué interface del router se debe configurar?

**R//.** La Interface para la configuración en Interface Fa 0/1

¿Cuantas subinterfaces se deben crear y configurar?

**R//.** 4 Subinterfaces.

¿Qué protocolo de encapsulamiento se debe configurar?

**R//.** El protocolo de encapsulamiento que se debe usar es el IEEE 802.1Q

¿Qué comandos TCP/IP debe utilizar para que que haya conectividad entre las PCs pertenecientes a la misma VLAN? 

![image](https://user-images.githubusercontent.com/78219039/195966124-81107762-4625-401a-a75b-7e44741ebdcb.png)

¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? 

![image](https://user-images.githubusercontent.com/78219039/195966100-25fcbc67-2a30-4a37-aaa9-917d4dd9e9e8.png)

¿Existe conectividad entre PCs pertenecientes a VLAN distintas? 

![image](https://user-images.githubusercontent.com/78219039/195966114-1d4add9a-ed1d-4cd8-86c9-55eb49a7e643.png)

¿Qué comando TCP/IP debe utilizar para la verificación del TELNET?

![image](https://user-images.githubusercontent.com/78219039/195966131-f3bb22f3-5ccd-4373-8835-f4fc992bf2dc.png)

Tráfico generado: Las siguientes imágenes muestran que existe un tráfico de paquetes en la red. 

![image](https://user-images.githubusercontent.com/78219039/195966325-c0a000f5-2f86-4813-9ae9-9386e012ad74.png)

![image](https://user-images.githubusercontent.com/78219039/195966332-83688095-8635-4406-8d63-5c806068bf9f.png)


# _**CONCLUSIÓN**_

En esta práctica del laboratorio nos dimos cuenta que fue necesario aplicar los conocimientos adquiridos en las clases de direccionamiento IPv4 en red LAN y subneteo, de misma manera pudimos reforzar los conocimientos implementados en los últimos laboratorios para el cableado estructurado y la configuración básica de los dispositivos.

# _**DESAFIO**_

Hubo una confusión en la asignación de la máscara subred para los PCs ya que esta asignación se dío de manera default porque no se les habia asignado uno anteriormente.

# _**REFERENCIAS**_

● Juan M. Aranda. Cisco Switch - Basic configuration. Slides. Disponible en OneNote.

● Networking Essentials. Module Group 5. Disponible en su netacad.

● 1.1.4packet-tracer-create-realistic-structured-cablinginthe-physical-workspaceand-cabling-devices-ina-rack

● Juan M. Aranda. Cisco Switch - Subneteo. Slides. Disponible en OneNote.

● https://sites.google.com/site/cursosciscoccna/cisco-3/6-enrutamiento-entre-las-vlan/1-2-interfaces-y-subinterfaces

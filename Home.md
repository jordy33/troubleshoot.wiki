# JDVR 
### Troubleshooting


1. Conectar al hub la raspberry pi y la camara antena GSM y GPS . 
2. Desconectar del hub el cable que viene del internet
3. Prender el equipo y poner el cronometro a 40 segundos
4. Dar 
```
ssh pi@10.0.0.1
```   
password : 
```
admin2020
```
5. Checar el internet
```
ping yahoo.com.mx
```
6. Si no contesta bien ir a paso 24
7. Sacar el IMEI mediante MQTT
8. Activar el ambiente
```
cd gnss
source venv/bin/activate
```
9. Correr mqtt
```
python3 mqtt.py
```
10. Copiar el IMEI
11. Conectar al hub el cable al internet
12. Ir a jdvr.dwim.mx:15672 Revisar que este el imei dado de alta y si no crearlo y ponerle permisos

13. Ir a JDVR y buscar el imei, si no existe avisarle a Cristal para que lo de de alta o uno mismo

14. Ver que aparezca el imei en la lista de dispositivos si no aparece dar
```
sudo supervisorctl restart all
```
Esperar 40 segundos

15. Darle Click en el video y esperar que salga la imagen. Si no sale la imagen, cambiar la camara

16. Si sale la imagen, desconectar la raspberry

17. Desconectar de la raspberry el cable utp del hub y la camara del hob

18. Poner un cable cruzado entre la raspberry y la camara

19. Prender la raspberry y ver la imagen.

20. Cerrar la raspberry y ver que reporte en rabbit. Si no abrir y checar cables 

21. Ir a ms03.trackermexico.com.mx y ver que reporte

22. Probar el boton de panico

23. Entregar a Cristal

24. Checar que el led de Power este prendido. Si no cambiar el cable USB. 

25. Checar que prenda el led NET si no prende cambiar el puente del sombrero PWR y GND

26.  Dar
```
ls /dev/cd*
```
27. Debe de aparecer

```
/dev/cdc-wdm0
```

Si no aparece el dispositivo cambiar el cable USB y Reiniciar la raspberry

29. Dar ping de nuevo a yahoo.com.mx si funciona ir al paso 6

30. Si no da ping Remplazar la SIM por otra.Sacar foto de sombrero con sim y mandarla a Cristal

31. Reiniciar la raspberry. o reiniciar la maquina con el siguiente comando
```
sudo supervisorctl restart all
```
32. Esperar 40 segundos y revisar si hay ping
```
ping yahoo.com.mx
```
33. Si da ping ir al paso 6 de caso contrario ir al paso 30

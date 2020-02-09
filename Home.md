# JDVR 
### Troubleshooting


1. Conectar al hub la raspberry pi y la camara . 
2. Desconectar del hub el cable que viene del internet
3. Prender el equipo y poner el cronometro a 40 segundos
4. Dar ssh pi@10.0.0.1   password : admin2020
5. Checar el internet
```
ping yahoo.com.mx
```
6. Si no contesta bien ir a paso 24
7. Dar 
```cd gnss```
8. Activar el ambiente
```
source venv/bin/activate
```
9. Correr mqtt
```python3 mqtt.py```
10. Copiar el IMEI
11. Conectar al hub el cable al internet
12. Ir a jdvr.dwim.mx:15672 Revisar que este el imei dado de alta y si no crearlo y ponerle permisos
13. Ir a JDVR y buscar el imei, si no existe avisarle a Cristal para que lo de de alta o uno mismo
14. Ver que aparezca el imei en la lista de dispositivos
15. Darle Click en el video y esperar que salga la imagen. Si no sale la imagen, cambiar la camara
16. Si sale la imagen, desconectar la raspberry
17. Desconectar de la raspberry el cable utp del hub y la camara del hob
18. Poner un cable cruzado entre la raspberry y la camara
19. Prender la raspberry y ver la imagen.
20. Cerrar la raspberry y ver que reporte en rabbit. Si no abrir y checar cables 
21. Ir a ms03.trackermexico.com.mx y ver que reporte
22. Probar el boton de panico
23. Entregar a Cristal


24.  Dar
```ls /dev/cd*```

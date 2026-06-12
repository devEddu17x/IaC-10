### ¿Por qué necesitamos Loki además de Prometheus si ya tenemos /metrics?

- Porque metrics solo expone un contador de errores, llamadas a endpoints, pero Loki permite guardar los logs para saber que paso, cuando y donde, mientras que Promethus permite obtener metricas del entorno de la aplicación como CPU, ram, etc

### ¿Qué ventaja aporta que las fuentes de datos de Grafana estén aprovisionadas como código y no creadas a mano?

- Que cualquiera que ejecute los contenedores ya tendra la configuracion correcta sin tener que recordarlas, o copiar y pegarlas a mano, lo que seria propenso a errores. De esta forma levantar todo solo toma un comando

### El panel "CPU contenedor" y el panel "CPU host" pueden mostrar valores muy distintos. ¿Por qué? ¿Cuál usarías para alertar sobre una aplicación concreta?

- Porque el CPU host involucra todos los procesos del servidor físico completo y el CPU contenedor toma su proceso principal que es la aplicacion, para una aplicacion concreta usaria la del contenedor ya que la aplicacion corre sobre el mismo, no sobre todo el host

### ¿Qué diferencia hay entre el evaluation interval y el pending period de una alarma?

- El evaluation interval es cada que tiempo hay que evaluar la condicion, y pending period durnate cuanto tiempo tiene que cumplirse la condicion para que se dispare una alarma.

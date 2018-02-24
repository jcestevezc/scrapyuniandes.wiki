SCRAPY PROJECT

-	python –m pip install scrapy	Opcional: Comando para instalar scrapy en el entorno general del computador.
-	mkdir ScrapyConsole	Creación del directorio donde se va a crear el proyecto
-	python –m venv ScrapyConsole	Creacion de entorno virtual para el proyecto
-		
-	cd ScrapyConsole	
-	cd Scripts	
-	activate	Activación del entorno virtual
-	pip install scrapy	Instalación de scrapy
-	cd..	
-	ScrapyConsole>scrapy startproject ScrapyConsole	
-	Pegar el proyecto o seguir el tutorial	https://www.youtube.com/watch?v=h-M0XHOj6k8

Para ejecutar se debe estar parado en el directorio donde esta creado el archivo scrapy.cfg
-	scrapy crawl spyderVariable -t csv
Nota: spyderVariable es la variable creada en el archivo spyder.py (name = 'spyderVariable')
En caso de que les aparezca un error deben instalar la siguiente librería:
-	pip install pypiwin32

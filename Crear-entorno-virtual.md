abrimos la consola en Windows con cmd  
instalamos django de manera global   
python -m pip install django --//opcional  
entramos en el disco c://  
instalamos la herramienta para crear entornos virtuales  
python -m pip install virtualenv  

creamos una carpeta para guardar los proyectos y el entorno virtual  
mkdir django  
cd django  
creamos el nuevo entorno virtual  
python -m venv virtualenv  
ya entramos en la carpeta cd virtualenv/Scripts/  
y activamos el entorno   
activate  
luego instalamos django dentro del entorno virtual  
python -m pip install django  

y luego podemos seguir instalando las dependencias   
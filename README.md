# Programacion-Orientada-a-Objetos
Luis Jose Cordova Ruiz
que es poo?
La poo o programacion orientada a objetos es basicamente una forma de programar. en vez de escribir codigo como si fuera una lista de pasos de arriba a abajo, pensamos en "objetos". un objeto es como algo de la vida real que tiene sus propios datos (atributos) y cosas que sabe hacer (metodos).

cuales son los pilares fundamentales de la poo?
son 4 pilares principales:

abstraccion

encapsulamiento

herencia

polimorfismo

cuales son las definiciones de cada pilar?
abstraccion: es esconder lo complicado y mostrar solo lo que el usuario necesita. por ejemplo cuando uso el blender para algun modelo, yo aplico un modificador y ya, me da igual todo el calculo de vertices por detras, solo veo el resultado.

encapsulamiento: es proteger los datos adentro de la clase para que no se dañen desde afuera. pones las variables en private y usas getters o setters para que si alguien intenta cambiar algo por error, el programa no explote.

herencia: es cuando una clase le pasa sus cosas a otra. sirve para reciclar codigo. si hago una clase general y luego quiero hacer versiones mas especificas, solo heredo y no tengo que volver a programar todo desde cero.

polimorfismo: es que varias clases distintas puedan responder a una misma orden pero cada una a su manera.

por que los lenguajes orientados a objetos dan soporte a la poo?
lenguajes como java o python usan poo porque resuelve muchos problemas cuando haces proyectos grandes. te deja reciclar codigo, es mas facil arreglar bugs porque sabes exactamente en que objeto esta el error, y si trabajas con mas gente cada quien hace sus clases sin dañarle el codigo al otro.

en que contextos es apropiado aplicar cada pilar?
abstraccion: cuando haces el diseño de como va a interactuar alguien con tu programa. por ejemplo una interfaz donde solo hay botones de guardar o borrar, y todo el proceso de base de datos esta escondido.

encapsulamiento: para proteger datos importantes. si estas haciendo un juego no quieres que un error del codigo le ponga la vida a un personaje en negativo, asi que la encapsulas para controlarla.

herencia: para crear jerarquias. digamos en el ark, haces una clase "dino" general con stats basicos y de ahi heredas para hacer un "rex" o un "dodo", asi no repites el codigo de movimiento para cada bicho.

polimorfismo: cuando tienes listas de cosas diferentes que hacen acciones parecidas. si tienes un inventario y haces una funcion de usar(), un arma hara daño y una pocion curara, pero el sistema central solo las llama igual a todas.

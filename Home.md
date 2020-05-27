# *SPACE-INVADER*

In questo esercizio proveremo a creare una copia  di Space-invaders, un videogioco sviluppato nel 1978 da Tomohiro Nishikado uno sviluppatore giapponese, che lavora nel campo videogiochi.
Inizialmente abiamo creato una schermata iniziale grazie al supporto del professore, che ha inizializzato una schermata molto semplice, ovvero uno schermo nero, con all'interno un vari pixel che si illuminano per simulare lo spazio e le stelle che vi sono all'interno.
La prima parte del progetto consiste nel costruire l'introduzione. Per prima cosa, si crea la classe SpaceInvaders (che contiene il main) e che estende la classe JFrame, con cui potremo creare la finestra per la GUI.

Per poter fare in modo che la chiusura della finestra corrisponda anche all'interruzione del programma, inseriamo anche il comando "this.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE)" nel costruttore della classe SpaceInvaders.

Dopo di che, si dichiara la classe Canvas, che viene estesa nella classe Space, in cui peraltro si imposta lo sfondo nero e la dimensione del canvas. Per creare l'introduzione vera e propria, viene creata la classe Intro, che estende la classe Space e quindi i metodi della classe Canvas. Pertanto, si eredita il metodo paint() di quest'ultima utilizzando un @Override e passando un oggetto di tipo Graphics (g). A questo punto andiamo ad aggiungere elementi grafici alla schermata di gioco agendo sull'oggetto g e modificando il colore e le dimensioni della scritta che comparirà.

Una volta costruita la nostra introduzione, che rappresenterà una scritta statica, creiamo un oggetto di tipo Intro nel costruttore di SpaceInvaders, lo aggiungiamo alla finestra, lo rendiamo visibile e lanciamo il metodo run() per avviare l'introduzione.

Il metodo run() richiama al suo interno il metodo paint(), che a sua volta richiama semplicemente il metodo paint().

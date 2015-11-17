Composition de Kleisli
===================  


La composition des fonctions est une technique de programmation qui permet de construire des fonctions complexes à partir des fonctions simples. Lors de l’exécution, on aura un pipeline dans lequel le résultat de la première fonction est transmis à la deuxième et ainsi de suite. 
Cependant, comment construire ce pipeline tout en considérant le risque d’échec lors de l’exécution des fonctions ?
 
Supposons qu'on voudrait implémenter la composition des deux fonctions suivantes : 

![enter image description here](http://chart.googleapis.com/chart?cht=tx&chl=f%28x%29%20=%20%5Cfrac%7B100%7D%7Bx%7D%20%20%5C:%20%5C:%20avec%20%5C:%20%20x%20%5Cneq%20%200)
![enter image description here](http://chart.googleapis.com/chart?cht=tx&chl=et%5C:%5C:%20%20%20g%28x%29=Log%28x%29%5C:%20%5C:%20avec%5C:%20%20x%3E%200)

La composition donne la fonction h(x) :
![enter image description here](http://chart.googleapis.com/chart?cht=tx&chl=h%28x%29=Log%28%5Cfrac%7B100%7D%7Bx%7D%29%20%20%5C:%20avec%20%5C:%20%20x%20%3E%20%200)

Dans cet article, on va essayer d’implémenter cette composition afin d’aboutir à une écriture qui soit équivalente à l’écritue mathématique de composition des fonctions : 
h = g ○ f 
Dans ce qui suit, on va utiliser Scala comme langage de programmation.

Définition des fonctions
----------------------------------
Commençant d’abord par déclarer les fonctions division et logarithme : 

> def division( x : Int ) : Option[Double] =   if (x != 0) Some( 100 / x ) else None 

> def logarithme(x : Int) : Option[Double] = if (x > 0) Some(Math.log(x)) else None  

Ces fonctions retournent une Option, qui est une enveloppe de type qui pourrait contenir les deux cas, soit le cas de succès, soit le cas d'échec.
La question qui se pose est : comment composer ces deux fonctions, tout en évitant de gérer à chaque fois le cas d'erreur ? 


Méthodes classiques de composition
----------------------------------------------------
Il est possible de faire cette composition grâce à la fonction flatMap des Options, la composition des deux fonctions division et logarithme peut s’écrire de cette forme : 
> def composition(x : Double) : Option[Double] = division(x) flatMap logarithme

ou avec le for-comprehension de Scala :
>def composition(x : Double)  : Option[Double] = for{
							                 y <- division(x)
					                                 z <- logarithme(y)
                        } yield z

Bien que ces deux écritures réalisent bien la composition de deux fonctions, mais elles ne sont pas proches de l’écriture mathématique de composition vers laquelle on voudrait aboutir qui est : h = g ○ f.
Le but est d’ecrire cette composition sans faire référence aux arguments afin d’arriver à une expression décrite que par des fonctions.

Méthode de composition de Kleisli
-------------------------------------------------
Kleisli permet de faire composer deux fonctions d’une manière abstraite grâce aux opréateurs qu’il propose.
En effet, Kleisli est caractérisé par le triplet [M,A,B]  tel que : 
- M est une enveloppe de type tel que M[B] sera son le type de retour de la fonction.
- A est le type de départ de la fonction
- B est le type du résultat en cas de succès.

Un Kleisli caractérisé par le triplet [M,A,B] est le résultat d’emballage d’une fonction du type : A => M[B]
En réalité, M[B] est une monade disposant des deux fonctions : 
-    unit ou return de type : A => M[A] 
-    bind de type : M[A] => (A => M[B]) => M[B] qui est représentée par la fonction flatMap.

Dans la suite, on va utiliser Kleisli de la librairie scalaz qui est une librairie scala dédiée à la programmation fonctionnelle. 

Dans notre cas, la fonction division est du type : Double => Option[Double] et la fonction logarithme est du type : Double => Option[Double]. Donc on pourrait très bien les emballer dans un type de Kleisli comme suit : 
>val divisionK       =  Kleisli {    division     }
val logarithmeK =  Kleisli {  logarithme  }

divisionK et logarithmeK sont deux Kleisli caractérisés par le triplet : [Option,Double,Double].

Le but de la composition est de partir d’un Kleisli caractérisé par le triplet [M,A,B] et un Kleisli de [M,B,C] pour aboutir à un kleisli de [M,A,C].

Pour la composition, ces deux conditions doivent être vérifiées : 
-  La même enveloppe de type M pour les deux Kleisli 
-  Le type d’arrivé de la fonction du premier Kleisli doit être le type de départ de la fonction du second Kleisli.                                                   

Donc, on pourrait très bien composer les fonctions divisionK et logarithmeK d'une manière assez simple en utilisant l'opérateur compose ou <=< de Kleisli : 
 >val compositionK = logarithmeK <=< divisionK
 
ou avec la fonction compose de kleisli
>val compositionK = logarithmeK compose divisionK

Si on voudrait s'approcher d'une écriture qui reflète le plus l'ordre de l'exécution des fonctions on pourrait envisager d'utiliser l'opérateur >=> de Kleisli : 
>val compositionK = divisionK >=> logarithmeK

ou avec la fonction andThen de kleisli 
>val compositionK = divisionK andThen logarithmeK

Une troisième manière de composition est possible avec l'opérateur >==> et l'opérateur <==< qui est différent des autres types de composition, en fait il suffit d’un seul Kleisli par exemple Kleisli de [M,A,B] et de le composer avec une fonction du type B => M[C] pour aboutir à un Kleisli de [M,A,C]. L'écriture de la fonction résultante devient :
>val compositionK = divisionK >==> logarithme 
   
ou
>val compositionK = logarithmeK  <==< division

Il est à noter que toutes les compositions ci dessus vont nous conduire aux mêmes résultats.

Enfin, il ne reste plus que d'appliquer le Kleisli résultant compositionK sur des inputs : 
>compositionK(0)     // renvoie None  (échoue à la première fonction division) 
compositionK(-10)     // renvoie None  (échoue à la deuxième fonction logarithme )
compositionK(100)     // renvoie Some(0.0)
compositionK(2)        // renvoie Some(3.912023005428146)

Transformation de Kleisli
------------------------------------
On se suppose maintenant qu’on voudrait lire une valeur de la console et la fournir à compositionK. On suppose qu’on a déjà la fonction lireConsole qui va essayer de lire un Double de la console et renvoie un Try[Double] 
>def lireConsole(u : Unit) : Try [Double] = Try(Console.readLine("Entrer une valeur :").toDouble)

Définissons un Kleisli lireConsoleK : 
>val lireConsoleK = Kleisli { lireConsole }

La fonction lireConsole est du type : Unit => Try[Double] donc on obtient un Kleisli caractérisé par le triplet : [Try, Unit, Double], alors que nous, on aimerait bien l’enchaîner avec un Kleisli du type : [Option,Double,Double]. 
Il faudrait donc transformer Kleisli de [Try, Unit, Double] en un Kleisli de [Option, Unit, Double].
Kleisli donne la possibilité de faire cette transformation avec la fonction mapK. 
Définissons tout d'abord une fonction paramétrée T : transform[T] qui permettra de partir du type Try[T] vers le type Option[T].

>def transform[T]( t : Try[T] ) : Option[T]  = t match {
                                                                           case Success(e) => Some(e)
                                                                           case Failure(e) => None
                                                                      }
                                                                      
Par la suite, il suffit de fournir la fonction transform à la fonction mapK afin de créer un Kleisli de [Option, Unit, Double] à partir d’un Kleisli de [Try, Unit, Double].
Finalement, il ne reste plus que de composer la fonction compositionK avec lireConsoleK transformée avec la fonction transform, on obtient donc Kleisli de [Option, Unit, Double] : 
> val deuxiemeCompositionK =  compositionK <=< (lireConsoleK mapK transform)

Finalement, exécutons deuxiemeCompositionK et comparons son résultat avec r : 
>deuxiemeCompositionK()  //    Entrer une valeur : 2
                                           //    Some(3.912023005428146)
compositionK(2)        //     Some(3.912023005428146)

Conclusion 
----------------
Dans cet article, on a montré la composition de Kleisli pour des fonctions qui renvoient un Try ou une Option. Il serait possible de réaliser cette composition pour des fonctions qui renvoient d’autres types monadiques comme Future ou Either. 
Sous le capot la composition de Kleisli, il y a des concepts algébriques qui proviennent essentiellement de [la théorie des catégories](https://fr.wikipedia.org/wiki/Th%C3%A9orie_des_cat%C3%A9gories)  que je vous invite à découvrir.

BIO
-----
Othman DOGHRI est principalement développeur autour des technologies JAVA. Il a participé à l’étude et développement de plusieurs projets de systèmes d’informations. Il est passionné par les nouvelles technologies et intéressé par les paradigmes de programmation, particulièrement la programmation fonctionnelle. 

Section 
-----------
Architecture & Design, Développement

Tag 
-----
Programmation Fonctionnelle, Composition, Kleisli, Monades, Scala, Langages JVM

Références 
----------------

[https://github.com/scalaz/scalaz/blob/series/7.2.x/core/src/main/scala/scalaz/Kleisli.scala](https://github.com/scalaz/scalaz/blob/series/7.2.x/core/src/main/scala/scalaz/Kleisli.scala)
[http://www.casualmiracles.com/2012/07/02/a-small-example-of-kleisli-arrows/](http://www.casualmiracles.com/2012/07/02/a-small-example-of-kleisli-arrows/)
[http://eed3si9n.com/learning-scalaz/Composing+monadic+functions.html](http://eed3si9n.com/learning-scalaz/Composing+monadic+functions.html)
[https://fr.wikipedia.org/wiki/Monade_%28informatique%29](https://fr.wikipedia.org/wiki/Monade_%28informatique%29)


article_singleton_java:
  titre: "# Le Patron de Conception Singleton en Java"
  
  resume_technique: |
    ## Résumé Technique (Infobox)

    | Caractéristique | Description |
    | :--- | :--- |
    | **Nom** | Singleton |
    | **Catégorie** | Patron de Création (*Creational Pattern*) |
    | **Origine** | Gang of Four (GoF), 1994 |
    | **Portée** | Objet / Classe |
    | **Objectif Principal** | Garantir l'unicité d'une instance et fournir un accès global. |
    | **Complexité** | Faible (Conceptuelle) à Élevée (Implémentation Thread-Safe) |
    | **Utilisation Typique** | Gestionnaires de configuration, Pools de connexions, Logging, Caches. |
    | **Impact Architectural** | Introduit un état global ; couplage fort potentiel. |
    | **Alternative Moderne** | Injection de Dépendances (Scope Singleton). |

  section_1_introduction: |
    ## 1. Introduction et Contexte Historique

    Le **Singleton** est sans doute l'un des patrons de conception les plus emblématiques, mais aussi les plus débattus, du génie logiciel orienté objet. Formellement introduit et codifié par Erich Gamma, Richard Helm, Ralph Johnson et John Vlissides — collectivement connus sous le nom de **"Gang of Four" (GoF)** — dans leur ouvrage séminal *Design Patterns: Elements of Reusable Object-Oriented Software* publié en 1994 [1], ce patron répond à une problématique récurrente : comment s'assurer qu'une classe ne possède qu'une seule et unique instance tout en rendant cette instance accessible depuis n'importe quel point du système ?

    Dans l'écosystème Java, l'histoire du Singleton est intimement liée à l'évolution du langage lui-même, et plus spécifiquement à celle de son modèle de mémoire (**Java Memory Model - JMM**). Ce qui semblait être une implémentation triviale dans les premières versions de Java s'est révélé être un véritable casse-tête de concurrence, nécessitant des révisions profondes des spécifications du langage, notamment avec l'avènement de Java 5 (JSR-133). Cette complexité sous-jacente fait du Singleton un excellent cas d'étude pour comprendre les mécanismes de chargement de classes, de synchronisation et de visibilité mémoire dans la machine virtuelle Java (JVM).[2]

    Bien que souvent qualifié d'*"anti-pattern"* dans les architectures modernes favorisant le couplage faible et la testabilité, le Singleton demeure omniprésent, tant dans les bibliothèques standard du JDK (comme `java.lang.Runtime` ou `java.awt.Desktop`) que dans les infrastructures d'entreprise.[4] Comprendre le Singleton en profondeur, c'est comprendre l'équilibre précaire entre la commodité d'un accès global et les rigueurs d'une conception modulaire.

  section_2_theorie: |
    ## 2. Fondements Théoriques et Intention

    ### 2.1 Définition et Objectifs

    La définition canonique du Singleton, telle que formulée par le Gang of Four, tient en une phrase simple mais lourde de conséquences :

    > "Garantir qu'une classe n'a qu'une seule instance et fournir un point d'accès global à celle-ci."[1]

    Cette intention se décompose en deux responsabilités distinctes, ce qui place paradoxalement le Singleton en violation immédiate du **Principe de Responsabilité Unique (Single Responsibility Principle - SRP)** de l'acronyme SOLID :

    * **Contrôle de l'Instance :** La classe doit s'assurer qu'aucun autre objet ne peut l'instancier. Elle devient la gardienne de sa propre création, interceptant toute tentative de duplication.
    * **Point d'Accès Global :** Elle doit fournir une méthode universelle permettant aux clients d'obtenir l'instance unique sans avoir à connaître les détails de sa création ou de son cycle de vie. Cela remplace fonctionnellement les variables globales des langages procéduraux, tout en encapsulant l'état.[7]

    ### 2.2 Motivation et Analogie

    Pourquoi imposer une restriction aussi forte sur le nombre d'instances ? Dans de nombreux systèmes, l'existence de multiples instances de certains composants peut conduire à des comportements incorrects, des corruptions de données ou une utilisation inefficace des ressources.

    **Analogie du Monde Réel :** On cite souvent l'exemple du gouvernement d'un pays. Un pays peut avoir de nombreux citoyens, mais il ne possède qu'un seul gouvernement officiel à un instant T. "Le Gouvernement" est un point d'accès global identifiant le groupe en charge. Si deux gouvernements tentaient de légiférer simultanément pour le même territoire, le chaos s'ensuivrait.[6]

    **Contexte Logiciel :**
    * **Gestionnaires de Périphériques :** Si deux objets logiciels tentaient d'envoyer simultanément des instructions contradictoires à une imprimante sans coordination, le résultat physique serait un mélange incohérent de pages. Un Singleton "Spooler d'impression" résout ce problème en sérialisant les requêtes.[2]
    * **Systèmes de Fichiers et Logging :** Plusieurs composants doivent écrire dans un même fichier journal. Un Singleton Logger centralise les accès, gère les verrous de fichiers et garantit que les lignes de log ne sont pas entrelacées.[1]
    * **Configuration :** Un objet représentant la configuration de l'application (chargée depuis un fichier properties ou des variables d'environnement) doit être cohérent partout. Avoir deux instances de configuration avec des états divergents créerait des bugs imprévisibles.[7]

  section_3_architecture: |
    ## 3. Architecture et Modélisation UML

    La structure du Singleton est unique parmi les patrons de conception car elle est souvent auto-contenue. Elle ne nécessite pas nécessairement de hiérarchie de classes complexe ou d'interfaces externes pour fonctionner, bien qu'elle puisse en implémenter.

    ### 3.1 Diagramme de Classe Textuel

    Le diagramme UML du Singleton est minimaliste. Il repose sur la modification de la visibilité des membres de la classe pour contrôler l'accès.

    | Composant | Détails d'Implémentation | Rôle Architectural |
    | :--- | :--- | :--- |
    | **Classe** | `Singleton` | La classe qui assure sa propre unicité. |
    | **Attribut Statique** | `- static instance: Singleton` | Une variable de classe (stockée dans la zone Méthode/Metaspace de la JVM) qui détient la référence unique vers l'objet créé. Elle est privée pour empêcher l'accès direct et la modification externe.[1] |
    | **Constructeur** | `- Singleton()` | Un constructeur avec une visibilité privée (ou protégée). C'est la clé de voûte du pattern : cela empêche tout code extérieur d'utiliser l'opérateur `new Singleton()`. Seule la classe elle-même peut appeler ce constructeur.[6] |
    | **Méthode d'Accès** | `+ static getInstance(): Singleton` | Une méthode de classe publique (statique). Elle agit comme un "constructeur contrôlé". Elle contient la logique pour soit créer l'instance (si elle n'existe pas), soit retourner l'instance existante.[2] |

    ### 3.2 Sémantique des Participants

    * **Le Client :** N'importe quelle partie du code (classe, module) qui a besoin d'utiliser les services du Singleton. Le client ignore totalement si l'instance est créée à ce moment précis ou si elle existait depuis le démarrage de l'application. Il appelle simplement `Singleton.getInstance().service()`.
    * **Le Singleton :** Il combine le rôle de l'objet métier et celui de l'usine (Factory) de lui-même.

  section_4_concurrence_jmm: |
    ## 4. Analyse Approfondie du Modèle de Mémoire Java (JMM) et Concurrence

    Avant d'examiner les implémentations concrètes, il est impératif de comprendre le contexte d'exécution concurrentielle en Java, car c'est là que résident 90% des erreurs d'implémentation du Singleton.

    ### 4.1 Le Défi de l'Atomicité et de la Visibilité

    Dans une architecture multithread, deux problèmes majeurs menacent le Singleton :

    1.  **Race Condition (Condition de Course) :** Si deux threads vérifient simultanément si l'instance est nulle (le fameux `if (instance == null)`), ils peuvent tous deux entrer dans le bloc de création. Le résultat est la création de deux instances distinctes, violant le contrat d'unicité. Cela se produit souvent lors de l'initialisation paresseuse (*Lazy Initialization*).[1]
    2.  **Visibilité Mémoire :** Même si un thread crée l'instance, il n'est pas garanti que les autres threads voient immédiatement cette référence non-nulle. Les caches CPU et les optimisations du compilateur peuvent retarder la propagation de cette écriture en mémoire principale.

    ### 4.2 Le Réordonnancement des Instructions

    Le danger le plus subtil provient du **réordonnancement des instructions (Instruction Reordering)**. Lorsqu'on écrit `instance = new Singleton();`, la JVM effectue en réalité trois opérations distinctes au niveau bytecode/assembleur :

    1.  Allouer de la mémoire pour l'objet.
    2.  Invoquer le constructeur pour initialiser les champs de l'objet.
    3.  Assigner l'adresse mémoire à la variable `instance`.

    Sans contraintes strictes (comme `volatile`), le compilateur JIT ou le processeur peut intervertir les étapes 2 et 3. Un thread A pourrait effectuer 1 et 3. À cet instant, la variable `instance` n'est plus nulle, mais pointe vers un objet partiellement initialisé (dont le constructeur n'a pas fini de s'exécuter). Si un thread B arrive à ce moment précis, voit que `instance != null` et tente de l'utiliser, il plantera ou utilisera des données corrompues. C'est ce phénomène qui a rendu le "Double-Checked Locking" impossible à implémenter correctement avant Java 5.[9]

  section_5_implementations: |
    ## 5. Catalogue des Implémentations en Java (Évolution et Variantes)

    Nous allons parcourir les implémentations du Singleton, de la plus naïve à la plus robuste, en analysant pour chacune ses implications techniques.

    ### 5.1 Implémentation Naïve (Lazy Initialization - Non Thread-Safe)

    C'est souvent la première version enseignée, mais elle est dangereuse en production multithread.

    ```java
    public class NaiveSingleton {
        private static NaiveSingleton instance;
        
        private NaiveSingleton() {
            // Initialisation lourde possible ici
        }

        public static NaiveSingleton getInstance() {
            if (instance == null) {
                instance = new NaiveSingleton();
            }
            return instance;
        }
    }
    ```

    **Avantages :**
    * **Initialisation paresseuse (*Lazy Loading*) :** L'objet n'est créé que si nécessaire, économisant la mémoire et le temps de démarrage.[1]

    **Inconvénients :**
    * **Non Thread-Safe :** Comme expliqué précédemment, plusieurs threads peuvent passer la barrière `if (instance == null)` simultanément, créant plusieurs objets. À éviter absolument dans tout environnement serveur.[5]

    ### 5.2 Implémentation Synchronisée (Thread-Safe mais Lente)

    Pour corriger le problème de concurrence, on rend la méthode d'accès synchronisée.

    ```java
    public class SynchronizedSingleton {
        private static SynchronizedSingleton instance;
        private SynchronizedSingleton() {}

        public static synchronized SynchronizedSingleton getInstance() {
            if (instance == null) {
                instance = new SynchronizedSingleton();
            }
            return instance;
        }
    }
    ```

    **Avantages :**
    * **Sûreté absolue des threads :** Le mot-clé `synchronized` garantit qu'un seul thread à la fois peut exécuter la méthode.[3]

    **Inconvénients :**
    * **Performance catastrophique :** La synchronisation impose un coût de verrouillage (*lock overhead*) à chaque appel, même lorsque l'instance existe déjà depuis longtemps. Dans une application à fort trafic appelant fréquemment `getInstance()`, cela crée un goulot d'étranglement inutile, dégradant les performances d'un facteur 100 ou plus par rapport à un accès direct.[9]

    ### 5.3 Initialisation Immédiate (Eager Initialization)

    On délègue la gestion de la thread-safety à la JVM en créant l'instance au chargement de la classe.

    ```java
    public class EagerSingleton {
        // Création immédiate (final assure l'immutabilité de la référence)
        private static final EagerSingleton INSTANCE = new EagerSingleton();
        
        private EagerSingleton() {}

        public static EagerSingleton getInstance() {
            return INSTANCE;
        }
    }
    ```

    **Avantages :**
    * Simplicité, robustesse et Thread-Safety garanti par le `ClassLoader` sans besoin de synchronisation explicite.[4]

    **Inconvénients :**
    * **Perte du Lazy Loading :** L'instance est créée dès que la classe est référencée, même si l'application ne l'utilise jamais. Si l'initialisation implique des connexions réseau ou fichiers lourds, cela ralentit le démarrage de l'application inutilement. De plus, cela empêche la gestion d'exceptions durant la construction (sauf via un bloc statique).[15]

    ### 5.4 Le Verrouillage à Double Vérification (Double-Checked Locking - DCL)

    C'est l'optimisation historique visant à combiner Lazy Loading et performance. On ne synchronise que la portion de code critique (la création).

    ```java
    public class DCLSingleton {
        // Le mot-clé VOLATILE est obligatoire depuis Java 5
        private static volatile DCLSingleton instance;
        
        private DCLSingleton() {}

        public static DCLSingleton getInstance() {
            if (instance == null) { // 1ère vérification (sans verrou)
                synchronized (DCLSingleton.class) {
                    if (instance == null) { // 2ème vérification (avec verrou)
                        instance = new DCLSingleton();
                    }
                }
            }
            return instance;
        }
    }
    ```

    **Analyse Technique :**
    1.  La **première vérification** évite le verrouillage une fois l'instance créée, offrant des performances proches de l'accès direct.
    2.  La **deuxième vérification** (dans le bloc `synchronized`) assure qu'aucun autre thread n'a créé l'instance entre la première vérification et l'acquisition du verrou.
    3.  **Le rôle critique de `volatile` :** Comme vu dans la section JMM, `volatile` empêche le réordonnancement des instructions d'écriture. Il garantit la relation *"Happens-Before"*, assurant que l'initialisation complète de l'objet (constructeur) est visible en mémoire avant que la référence ne soit assignée à `instance`.[1] Sans `volatile`, cette implémentation est bugguée.

    ### 5.5 L'Idiome du Support d'Initialisation à la Demande (Bill Pugh Singleton)

    Proposée par William Pugh, cette technique utilise une classe interne statique pour différer l'initialisation. Elle est considérée comme la méthode "standard" pour les Singletons basés sur des classes avant l'ère des Enums.

    ```java
    public class BillPughSingleton {
        private BillPughSingleton() {}
        
        // Classe interne statique : non chargée au démarrage de BillPughSingleton
        private static class SingletonHelper {
            private static final BillPughSingleton INSTANCE = new BillPughSingleton();
        }

        public static BillPughSingleton getInstance() {
            return SingletonHelper.INSTANCE;
        }
    }
    ```

    **Mécanisme :** Quand la classe `BillPughSingleton` est chargée, la classe interne `SingletonHelper` ne l'est pas. Elle n'est chargée que lors de l'appel effectif à `getInstance()`.

    **Avantages :**
    * Lazy Loading réel.
    * Thread-Safety garanti par la JVM (l'initialisation de classe est atomique).
    * Aucune surcharge de synchronisation (`synchronized` n'est pas utilisé explicitement).[9]

    ### 5.6 L'Approche Enum : La Recommandation de Joshua Bloch

    Dans son livre *Effective Java*, Joshua Bloch préconise l'utilisation d'un type enum à un seul élément.

    ```java
    public enum EnumSingleton {
        INSTANCE;
        
        // Méthodes métier
        public void operation() {
            System.out.println("Opération Singleton");
        }
    }
    ```

    **Avantages Uniques :**
    * **Sérialisation Native :** Java garantit intrinsèquement que les constantes d'enum ne sont jamais dupliquées lors de la désérialisation, un problème complexe à résoudre avec les classes classiques.[18]
    * **Protection contre la Réflexion :** Le langage interdit l'instanciation réflexive des enums, fermant une faille de sécurité majeure.[20]
    * **Concision :** C'est le code le plus court et le plus propre.

    **Limites :** Un Enum ne peut pas étendre une autre classe (car il étend déjà `java.lang.Enum`), bien qu'il puisse implémenter des interfaces. Il ne supporte pas non plus le Lazy Loading strict de la même manière que l'idiome Bill Pugh (le chargement de la classe Enum initialise la constante).[6]

  section_6_securite: |
    ## 6. Sécurité et Robustesse : Attaques et Défenses

    Un Singleton mal protégé peut voir son unicité brisée par des fonctionnalités avancées de Java.

    ### 6.1 La Menace de la Réflexion

    La réflexion (`java.lang.reflect`) permet d'accéder aux membres privés d'une classe. Un attaquant peut rendre le constructeur privé accessible et créer de nouvelles instances.

    **Code d'Attaque :**
    ```java
    Constructor constructor = Singleton.class.getDeclaredConstructor();
    constructor.setAccessible(true); // Violation de l'encapsulation
    Singleton instance2 = constructor.newInstance();
    ```

    **Défense :**
    Dans le constructeur privé, on peut ajouter une vérification pour lancer une exception si l'instance existe déjà.

    ```java
    private Singleton() {
        if (instance != null) {
            throw new RuntimeException("Instanciation interdite via réflexion!");
        }
    }
    ```
    *Note : L'implémentation Enum est immunisée nativement contre cette attaque.*[21]

    ### 6.2 Les Pièges de la Sérialisation Java

    Si un Singleton implémente `Serializable` pour être sauvegardé sur disque ou transmis via réseau, la désérialisation (`ObjectInputStream.readObject()`) crée par défaut une nouvelle instance de la classe, sans passer par le constructeur. On se retrouve avec deux objets distincts (l'original et la copie désérialisée).

    **Défense : La méthode `readResolve()`**
    Il faut implémenter la méthode spéciale `readResolve()`. La JVM appelle cette méthode juste après la désérialisation. L'objet qu'elle retourne remplace l'objet désérialisé (qui est alors garbage collecté).

    ```java
    protected Object readResolve() {
        return getInstance(); // Retourne l'instance unique existante
    }
    ```

    De plus, tous les champs d'instance doivent être déclarés `transient` pour éviter qu'un flux de données malveillant ne capture une référence à l'objet désérialisé avant l'appel à `readResolve`.[23]

    ### 6.3 Le Problème du Clonage

    Si la classe Singleton étend une classe implémentant `Cloneable`, il est possible d'invoquer `clone()`, ce qui duplique l'objet.

    **Défense :** Surcharger `clone()` pour lever une exception `CloneNotSupportedException`.[21]

    ### 6.4 Contextes de ClassLoaders Multiples

    Dans les conteneurs de servlets (Tomcat, Jetty) ou les environnements OSGi, chaque application web possède son propre `ClassLoader`. Le Singleton est unique par ClassLoader, et non par JVM. Si la classe Singleton est chargée par deux ClassLoaders différents (ex: deux applications déployées embarquant la même librairie), il y aura deux instances en mémoire.

    **Solution :** Charger le Singleton via un ClassLoader parent partagé (Common ClassLoader) ou déléguer la gestion du Singleton au conteneur (Spring/EJB).[26]

  section_7_cas_utilisation: |
    ## 7. Cas d'Utilisation dans le JDK et les Bibliothèques Standards

    Le JDK utilise abondamment le Singleton pour les points d'entrée système.

    ### 7.1 `java.lang.Runtime`

    C'est l'exemple canonique de l'implémentation Eager. Chaque application Java possède une instance unique de la classe `Runtime` qui permet l'interface avec l'environnement d'exécution (mémoire, GC, arrêt de la JVM).

    ```java
    public class Runtime {
        private static final Runtime currentRuntime = new Runtime();
        public static Runtime getRuntime() { return currentRuntime; }
        private Runtime() {}
    }
    ```
    L'initialisation immédiate est justifiée car l'objet est essentiel dès le lancement.[4]

    ### 7.2 `java.awt.Desktop`

    Utilisé pour interagir avec le bureau graphique (ouvrir un fichier, lancer le navigateur). Il utilise une initialisation plus complexe (Lazy/Factory) car l'environnement graphique peut ne pas être supporté (mode Headless). La méthode `getDesktop()` vérifie le contexte avant de retourner l'instance ou de lancer une exception.[29]

    ### 7.3 `java.lang.System` (Pseudo-Singleton)

    Bien que la classe `System` ne soit pas instanciable (constructeur privé) et expose des champs statiques (`out`, `in`, `err`), elle fonctionne conceptuellement comme un Singleton : un point d'accès global unique aux ressources système. C'est une variante où la classe elle-même agit comme l'instance.[5]

  section_8_architecture_moderne: |
    ## 8. Le Singleton dans l'Architecture Moderne : Anti-Pattern ou Nécessité ?

    Le statut du Singleton a évolué d'une "bonne pratique" à un "anti-pattern" suspect. Pourquoi ce revirement ?

    ### 8.1 Le Conflit avec les Tests Unitaires

    Le Singleton est l'ennemi juré du test unitaire isolé.[30]

    * **État Global Persistant :** Contrairement aux objets instanciés dans un `setUp()`, un Singleton survit à la fin du test. Si le Test A modifie l'état interne du Singleton (ex: change une URL de config), le Test B qui s'exécute ensuite héritera de cet état "sale" et échouera de manière aléatoire (*Flaky Test*).
    * **Difficulté de Mocking :** Les frameworks de mock standards (Mockito classique) reposent sur l'héritage pour créer des doublures. Il est difficile de mocker une méthode statique comme `Singleton.getInstance()`. Cela force les développeurs à utiliser des outils plus lourds comme PowerMock ou Mockito-inline, qui manipulent le bytecode.[33]

    ### 8.2 Singleton vs Injection de Dépendances (Spring/CDI)

    L'industrie a migré vers l'Inversion de Contrôle (IoC). Au lieu qu'un objet aille chercher son Singleton (`Database.getInstance()`), on lui injecte via le constructeur.

    **Approche Singleton GoF (Couplage Fort) :**
    ```java
    class Service {
        void traiter() {
            Logger.getInstance().log("Traitement"); // Dépendance cachée et dure
        }
    }
    ```

    **Approche Injection de Dépendances (Couplage Faible) :**
    ```java
    class Service {
        private final Logger logger;
        
        // Injection explicite via constructeur
        Service(Logger logger) { this.logger = logger; }
        
        void traiter() {
            logger.log("Traitement");
        }
    }
    ```

    Dans l'approche moderne, la classe `Logger` n'a plus besoin d'être un Singleton technique (pas de `static instance`). C'est le Conteneur IoC (Spring Context) qui est configuré pour ne créer qu'une seule instance de Logger et la distribuer partout. On parle alors de **Singleton Scope** (portée) et non de Singleton Pattern. C'est architecturalement supérieur car cela permet de remplacer le Logger par un `MockLogger` dans les tests unitaires sans changer le code du Service.[32]

    ### 8.3 Refactoring vers une Architecture Testable

    Pour moderniser un code legacy utilisant des Singletons statiques, la stratégie recommandée est :

    1.  Extraire une interface du Singleton (ex: `ILogger`).
    2.  Faire implémenter cette interface par le Singleton.
    3.  Modifier les clients pour qu'ils acceptent `ILogger` dans leur constructeur, au lieu d'appeler `getInstance()` directement.
    4.  Dans le code de production, passer `Singleton.getInstance()`. Dans les tests, passer `new MockLogger()`.

  section_9_synthese_comparative: |
    ## 9. Synthèse Comparative des Implémentations

    Le tableau ci-dessous résume les compromis techniques de chaque approche pour aider au choix d'implémentation.

    | Méthode | Lazy Loading | Thread-Safe | Performance | Résistance Sérialisation | Verdict Expert |
    | :--- | :---: | :---: | :--- | :---: | :--- |
    | **Naïve** | Oui | ❌ Non | Élevée | ❌ Non | **À proscrire** (Danger absolu). |
    | **Synchronisée** | Oui | ✅ Oui | 🔻 Très Faible | ❌ Non | **À éviter** (Goulot d'étranglement). |
    | **Eager (Static Final)** | ❌ Non | ✅ Oui | ⭐ Optimale | ❌ Non | **Bon choix** si l'objet est léger. |
    | **Double-Checked Locking** | Oui | ✅ Oui* | ⭐ Élevée | ❌ Non | **Complexe.** Nécessite `volatile` et Java 5+. |
    | **Bill Pugh (Holder)** | Oui | ✅ Oui | ⭐ Élevée | ❌ Non | **Excellente.** Standard pour les classes. |
    | **Enum (Bloch)** | Non strict** | ✅ Oui | ⭐ Élevée | ✅ Oui (Natif) | **Recommandée.** La plus robuste et sûre. |

    *\*Avec `volatile` correctement utilisé.*
    *\*\*L'enum est chargé (et donc initialisé) dès le premier accès à l'un de ses membres, ce qui est techniquement du Lazy Loading par rapport au démarrage de l'application, mais moins contrôlable que Bill Pugh.*

  section_10_conclusion: |
    ## 10. Conclusion

    Le Singleton en Java est bien plus qu'un simple exercice de style ; c'est un prisme à travers lequel on observe l'histoire de la concurrence et de l'architecture logicielle.

    S'il reste un outil pertinent pour des besoins techniques spécifiques (drivers, logging, caches), son utilisation structurelle pour porter la logique métier est aujourd'hui découragée au profit de l'Injection de Dépendances. L'architecte logiciel moderne doit savoir l'implémenter avec rigueur — privilégiant l'approche **Enum** ou **Bill Pugh** pour éviter les pièges de la mémoire partagée — tout en restant conscient que le meilleur Singleton est souvent celui qu'on laisse le conteneur IoC gérer à notre place. La maîtrise du Singleton n'est donc pas seulement de savoir l'écrire, mais de savoir quand ne pas l'utiliser.
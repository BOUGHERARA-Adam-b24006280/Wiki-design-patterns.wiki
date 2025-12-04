# Définition
Le Singleton est un pattern qui garantit qu’une classe n’a qu’une seule instance et fournit un point d’accès global à cette instance.

## Singleton — Avantages
![Diagramme UML du Singleton .](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fb/Singleton_UML_class_diagram.svg/2560px-Singleton_UML_class_diagram.svg.png)

### Avantages
- **Une seule instance contrôlée** :  
  Garantit qu’une classe n’a qu’une instance unique, évitant les incohérences et les doublons dans les données partagées.  
  Exemple : une configuration globale ne peut pas être modifiée par deux instances différentes en même temps.

- **Accès global à l’instance** :  
  La méthode getInstance() permet d’accéder facilement à l’instance unique depuis n’importe quelle classe du programme. Cela simplifie la gestion des ressources partagées.

- **Économie de ressources** :  
  Utile pour gérer des objets lourds, comme une connexion à une base de données ou le chargement d’un fichier de configuration, car ils ne sont créés qu’une seule fois.

- **Centralisation du contrôle** :  
  Toutes les informations et comportements partagés sont regroupés dans un seul objet, ce qui rend le code plus cohérent et plus facile à maintenir.

- **Simplifie le partage de données** :
  Toutes les classes utilisent la même instance, donc il n’y a pas besoin de passer l’objet partout.

- **Assure la cohérence des ressources** :
  Par exemple, une seule connexion à une base de données évite des conflits ou des ouvertures multiples.

### Exemple en Java
```java
public class Singleton {
    // Instance unique stockée dans un attribut privé statique
    private static Singleton instance;

    // Constructeur privé pour empêcher l'instanciation directe
    private Singleton() {}

    // Méthode publique pour récupérer l'instance
    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }

    // Exemple d'une méthode du Singleton
    public void afficherMessage() {
        System.out.println("Ceci est l'instance unique du Singleton !");
    }
}

// Utilisation
public class Main {
    public static void main(String[] args) {
        Singleton singleton = Singleton.getInstance();
        singleton.afficherMessage();
    }
}
```
## Singleton — Inconvénient

### Inconvénients

- **Difficile à tester** :  
  L’instance statique persiste entre différents tests, ce qui peut créer des effets de bord. Par exemple, si un test modifie l’état de l’instance, les tests suivants peuvent échouer à cause de cette modification.  
  Cela rend les tests unitaires moins indépendants.

- **Dépendance globale** :  
  Les classes qui utilisent le Singleton deviennent fortement couplées à celui-ci. Cela rend le code moins flexible et plus difficile à modifier ou à remplacer.

- **Problèmes en multithreading** :  
  Si plusieurs threads appellent getInstance() en même temps, plusieurs instances peuvent être créées si le Singleton n’est pas correctement synchronisé.

- **Peut masquer une mauvaise conception** :  
  Abuser du Singleton peut conduire à un code rigide et moins modulaire, car beaucoup de fonctionnalités se concentrent dans une seule classe.

- **Risque de contention** :
  Dans les applications multithread, si l’instance est utilisée par plusieurs threads, il faut ajouter de la synchronisation, ce qui peut ralentir le programme.

- **Difficulté à évoluer** :
  Si plus tard tu veux plusieurs instances ou des variantes, le code Singleton doit être refactorisé.

### Exemple en Java montrant le problème pour les tests

```java
public class Singleton {
    private static Singleton instance;
    private int compteur = 0;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }

    public void incrementer() {
        compteur++;
    }

    public int getCompteur() {
        return compteur;
    }
}

// Simulation de tests
public class TestSingleton {
    public static void main(String[] args) {
        Singleton s1 = Singleton.getInstance();
        s1.incrementer();
        System.out.println("Test 1 : " + s1.getCompteur()); // affiche 1

        Singleton s2 = Singleton.getInstance();
        System.out.println("Test 2 : " + s2.getCompteur()); // affiche encore 1, l'état persiste !
    }
}
```
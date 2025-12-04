# Singleton — Avantages

## Avantages
- **Une seule instance contrôlée** :  
  Garantit qu’une classe n’a qu’une instance unique, évitant les incohérences et les doublons dans les données partagées.  
  Exemple : une configuration globale ne peut pas être modifiée par deux instances différentes en même temps.

- **Accès global à l’instance** :  
  La méthode getInstance() permet d’accéder facilement à l’instance unique depuis n’importe quelle classe du programme. Cela simplifie la gestion des ressources partagées.

- **Économie de ressources** :  
  Utile pour gérer des objets lourds, comme une connexion à une base de données ou le chargement d’un fichier de configuration, car ils ne sont créés qu’une seule fois.

- **Centralisation du contrôle** :  
  Toutes les informations et comportements partagés sont regroupés dans un seul objet, ce qui rend le code plus cohérent et plus facile à maintenir.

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
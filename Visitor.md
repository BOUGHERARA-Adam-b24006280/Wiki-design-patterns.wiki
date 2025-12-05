# Le deisgn pattern de Visiteur en Java

![Diagramme UML du Visiteur](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9b/Visitor_design_pattern.svg/2560px-Visitor_design_pattern.svg.png)

## Résumé Technique (Infobox)

| Caractéristique | Description |
| :--- | :--- |
| **Nom** | Visiteur (*Visitor*) |
| **Catégorie** | Patron Comportemental (*Behavioral Pattern*) |
| **Origine** | Gang of Four (GoF), 1994 |
| **Portée** | Objet |
| **Objectif Principal** | Séparer un algorithme de la structure d'objets sur laquelle il opère. |
| **Complexité** | Élevée (Mécanique du "Double Dispatch") |
| **Utilisation Typique** | Compilateurs (AST), exportateurs de documents, systèmes de fichiers, analyse statique. |
| **Impact Architectural** | Facilite l'ajout d'opérations, complexifie l'ajout de nouvelles classes de données. |
| **Alternative Moderne** | Pattern Matching (Java 17+ : `switch` expressions). |

---

## 1. Introduction et Contexte Historique

Le **Visiteur** est souvent considéré comme l'un des patrons les plus sophistiqués et les plus mal compris du catalogue du **Gang of Four (GoF)**. Il répond à un dilemme fondamental de la Programmation Orientée Objet (POO) : le couplage entre les données et les comportements.

Le Visiteur propose un changement de paradigme radical : extraire le comportement hors de la classe pour le placer dans un objet externe, le "**Visiteur**". Historiquement crucial dans la conception de compilateurs (pour parcourir les Arbres Syntaxiques Abstraits - AST), ce patron permet d'ajouter de nouvelles fonctionnalités virtuelles sans jamais recompiler la structure de données cible.

Ce patron est un moyen de respecter le **Principe Ouvert/Fermé (OCP)** : la structure de données est **fermée** à la modification, mais le système est **ouvert** à l'ajout de nouvelles opérations (nouveaux visiteurs).

---

## 2. Fondements Théoriques et Intention

### 2.1 Définition et Objectifs

L'intention officielle du GoF est la suivante :

> "Représenter une opération à effectuer sur les éléments d'une structure d'objets. Le Visiteur vous permet de définir une nouvelle opération sans changer les classes des éléments sur lesquels elle opère."

### 2.2 Motivation et Analogie

**Analogie :** Un chantier est composé d'éléments (Murs, Tuyauterie, Électricité). Un **Inspecteur** (le Visiteur) est envoyé. Le Mur n'a pas besoin de savoir comment s'inspecter ; il implémente simplement la méthode `accept(Inspecteur i)` et le laisse faire son travail. Le comportement (inspection, taxation, impression) est externalisé.

**Contexte Logiciel :**
* **Compilateurs :** Un visiteur `CodeGenerator` et un visiteur `SemanticAnalyzer` peuvent parcourir le même Arbre Syntaxique Abstraite (AST) sans que les nœuds de l'arbre (`IfNode`, `ForNode`) ne doivent être modifiés.

---

## 3. Architecture et Modélisation UML

La clé du Visiteur réside dans une technique appelée le **Double Dispatch** (Double Répartition), simulant une résolution de méthode basée sur deux types dynamiques : celui du Visiteur ET celui de l'Élément.

### 3.1 Les Participants

| Composant | Rôle Architectural | Exemple |
| :--- | :--- | :--- |
| **Visitor** | Interface déclarant `visit(ConcreteElementA)`, `visit(ConcreteElementB)`, etc. | `interface ShapeVisitor` |
| **ConcreteVisitor** | Implémente l'algorithme spécifique. | `class XmlExportVisitor` |
| **Element** | Interface déclarant la méthode d'acceptation du visiteur. | `interface Shape` |
| **ConcreteElement** | Implémente la méthode `accept(Visitor v)` en appelant `v.visit(this)`. | `class Circle`, `class Square` |

### 3.2 Le Double Dispatch

Java est naturellement à **Single Dispatch** (le choix de la méthode dépend du type dynamique de l'objet receveur). Le Visiteur l'émule comme suit :

1.  **Premier Dispatch (polymorphisme de l'Élément) :** Le client appelle `element.accept(visitor)`. Le type réel de l'élément (ex: `Circle`) est résolu.
2.  **Deuxième Dispatch (polymorphisme du Visiteur) :** Dans la classe `Circle`, la méthode `accept` appelle **`visitor.visit(this)`**. Puisque `this` est un `Circle` connu localement, le compilateur lie cet appel à la surcharge `visit(Circle c)` du Visiteur.

---

## 4. Catalogue des Implémentations en Java

### 4.1 Implémentation Classique (GoF)

```java
// 1. L'interface Visiteur (Contrat rigide)
interface Visitor {
    void visit(Book book);
    void visit(Vinyl vinyl);
}

// 2. Les Éléments
interface Product {
    void accept(Visitor v);
}

class Book implements Product {
    // Implémente le Double Dispatch
    public void accept(Visitor v) { v.visit(this); }
    public double getPrice() { return 10.0; }
}

class TaxVisitor implements Visitor {
    public void visit(Book book) {
        // Logique métier spécifique au livre
        System.out.println("Taxe Livre: " + book.getPrice() * 0.05);
    }
    
    public void visit(Vinyl vinyl) {
        // Logique métier spécifique au vinyle
        System.out.println("Taxe Vinyl: " + vinyl.getPrice() * 0.20);
    }
}
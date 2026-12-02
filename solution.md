---
title: "4.0 Python - Programmation Orientée Objet (POO) - Solution"
description: "Découvre les fondamentaux de la programmation orientée objet en Python : classes, objets, méthodes, encapsulation, attributs de classe, héritage et méthode __str__."
show_toc: true
parent: "4.0 Python - Programmation Orientée Objet (POO)"
---

Voici une solution possible du challenge. Ce n'est pas la seule : si ton système offre les mêmes fonctionnalités et gère les mêmes cas d'erreur, il est tout aussi valable !

## Challenge

> Créez un système de gestion de bibliothèque en utilisant la POO. Le système doit comprendre les classes suivantes :
>
> 1. `Livre` : Représente un livre avec des attributs tels que titre, auteur, ISBN, et statut (emprunté ou disponible).
> 2. `Membre` : Représente un membre de la bibliothèque avec des attributs comme nom, ID de membre, et liste des livres empruntés.
> 3. `Bibliotheque` : Gère la collection de livres et les membres.
>
> Implémentez les fonctionnalités suivantes :
>
> - Ajouter et supprimer des livres de la bibliothèque
> - Enregistrer de nouveaux membres
> - Permettre aux membres d'emprunter et de retourner des livres
> - Afficher la liste des livres disponibles
> - Afficher la liste des livres empruntés par un membre
> - Rechercher un livre par titre ou auteur
>
> Assurez-vous d'utiliser l'encapsulation appropriée et de gérer les cas d'erreur (par exemple, emprunter un livre déjà emprunté).

```python
class Livre:
    def __init__(self, titre, auteur, isbn):
        self._titre = titre
        self._auteur = auteur
        self._isbn = isbn
        self._emprunte = False   # statut : False = disponible, True = emprunté

    def obtenir_titre(self):
        return self._titre

    def obtenir_auteur(self):
        return self._auteur

    def obtenir_isbn(self):
        return self._isbn

    def est_disponible(self):
        return not self._emprunte

    def marquer_emprunte(self):
        self._emprunte = True

    def marquer_disponible(self):
        self._emprunte = False

    def __str__(self):
        if self._emprunte:
            statut = "emprunté"
        else:
            statut = "disponible"
        return f"{self._titre} par {self._auteur} (ISBN {self._isbn}) - {statut}"


class Membre:
    _prochain_id = 1   # attribut de classe : ID attribué au prochain membre créé

    def __init__(self, nom):
        self._nom = nom
        self._id_membre = Membre._prochain_id
        Membre._prochain_id += 1
        self._livres_empruntes = []

    def obtenir_nom(self):
        return self._nom

    def obtenir_id(self):
        return self._id_membre

    def obtenir_livres_empruntes(self):
        return list(self._livres_empruntes)   # une copie : la liste interne reste protégée

    def ajouter_livre(self, livre):
        self._livres_empruntes.append(livre)

    def retirer_livre(self, livre):
        self._livres_empruntes.remove(livre)

    def __str__(self):
        return f"{self._nom} (membre n°{self._id_membre})"


class Bibliotheque:
    def __init__(self):
        self._livres = {}    # ISBN -> Livre
        self._membres = {}   # ID de membre -> Membre

    # --- Gestion des livres ---

    def ajouter_livre(self, livre):
        isbn = livre.obtenir_isbn()
        if isbn in self._livres:
            print(f"Erreur : un livre avec l'ISBN {isbn} existe déjà.")
            return False
        self._livres[isbn] = livre
        print(f"Livre ajouté : {livre.obtenir_titre()}")
        return True

    def supprimer_livre(self, isbn):
        if isbn not in self._livres:
            print(f"Erreur : aucun livre avec l'ISBN {isbn}.")
            return False
        livre = self._livres[isbn]
        if not livre.est_disponible():
            print(f"Erreur : « {livre.obtenir_titre()} » est emprunté, impossible de le supprimer.")
            return False
        del self._livres[isbn]
        print(f"Livre supprimé : {livre.obtenir_titre()}")
        return True

    # --- Gestion des membres ---

    def enregistrer_membre(self, nom):
        membre = Membre(nom)
        self._membres[membre.obtenir_id()] = membre
        print(f"Membre enregistré : {membre}")
        return membre

    def afficher_membres(self):
        print("Membres enregistrés :")
        if len(self._membres) == 0:
            print("(aucun)")
        for membre in self._membres.values():
            print(f"- {membre}")

    # --- Emprunts et retours ---

    def emprunter_livre(self, id_membre, isbn):
        if id_membre not in self._membres:
            print(f"Erreur : aucun membre n°{id_membre}.")
            return False
        if isbn not in self._livres:
            print(f"Erreur : aucun livre avec l'ISBN {isbn}.")
            return False
        membre = self._membres[id_membre]
        livre = self._livres[isbn]
        if not livre.est_disponible():
            print(f"Erreur : « {livre.obtenir_titre()} » est déjà emprunté.")
            return False
        livre.marquer_emprunte()
        membre.ajouter_livre(livre)
        print(f"{membre.obtenir_nom()} emprunte « {livre.obtenir_titre()} ».")
        return True

    def retourner_livre(self, id_membre, isbn):
        if id_membre not in self._membres:
            print(f"Erreur : aucun membre n°{id_membre}.")
            return False
        if isbn not in self._livres:
            print(f"Erreur : aucun livre avec l'ISBN {isbn}.")
            return False
        membre = self._membres[id_membre]
        livre = self._livres[isbn]
        if livre not in membre.obtenir_livres_empruntes():
            print(f"Erreur : {membre.obtenir_nom()} n'a pas emprunté « {livre.obtenir_titre()} ».")
            return False
        livre.marquer_disponible()
        membre.retirer_livre(livre)
        print(f"{membre.obtenir_nom()} retourne « {livre.obtenir_titre()} ».")
        return True

    # --- Affichages et recherche ---

    def afficher_livres_disponibles(self):
        print("Livres disponibles :")
        aucun = True
        for livre in self._livres.values():
            if livre.est_disponible():
                print(f"- {livre}")
                aucun = False
        if aucun:
            print("(aucun)")

    def afficher_livres_membre(self, id_membre):
        if id_membre not in self._membres:
            print(f"Erreur : aucun membre n°{id_membre}.")
            return
        membre = self._membres[id_membre]
        print(f"Livres empruntés par {membre} :")
        livres = membre.obtenir_livres_empruntes()
        if len(livres) == 0:
            print("(aucun)")
        for livre in livres:
            print(f"- {livre}")

    def rechercher_livre(self, texte):
        texte_minuscules = texte.lower()
        resultats = []
        for livre in self._livres.values():
            titre = livre.obtenir_titre().lower()
            auteur = livre.obtenir_auteur().lower()
            if texte_minuscules in titre or texte_minuscules in auteur:
                resultats.append(livre)
        if len(resultats) == 0:
            print(f"Aucun livre trouvé pour « {texte} ».")
        else:
            print(f"Livres trouvés pour « {texte} » :")
            for livre in resultats:
                print(f"- {livre}")
        return resultats
```

Quelques points clés :

- **Encapsulation** : tous les attributs commencent par un underscore. On ne les lit et on ne les modifie qu'à travers des méthodes (`obtenir_titre()`, `marquer_emprunte()`…), comme `CompteBancaireSecurise` dans la ressource.
- **Statut d'un livre** : un booléen suffit (`_emprunte`). La méthode `__str__` le traduit en « emprunté » ou « disponible » à l'affichage.
- **Livres empruntés d'un membre** : `obtenir_livres_empruntes()` renvoie une copie de la liste (`list(...)`), pour qu'on ne puisse pas la modifier depuis l'extérieur de la classe, comme `obtenir_releve()` dans la ressource.
- **ID des membres** : c'est l'attribut de classe `_prochain_id`, partagé par tous les membres, qui fournit un ID unique à chaque nouveau membre, comme `nombre_employes` dans la classe `Employe` de la ressource. C'est `enregistrer_membre()` qui crée le membre à partir de son nom et le renvoie.
- **Collections de la bibliothèque** : les livres sont rangés dans un dictionnaire dont les clés sont les ISBN, et les membres dans un dictionnaire dont les clés sont leurs ID. On retrouve ainsi directement un livre ou un membre à partir de son identifiant.
- **Cas d'erreur** : chaque méthode vérifie que le membre et le livre existent dans la bibliothèque, qu'un livre n'est pas déjà emprunté, qu'on ne retourne que les livres qu'on a empruntés, et qu'on ne supprime pas un livre emprunté. En cas d'erreur, elle affiche un message et renvoie `False` ; sinon elle renvoie `True`.
- **Recherche** : `rechercher_livre()` compare en minuscules (`lower()`), pour que « ORWELL » trouve « George Orwell », et accepte un morceau du titre ou du nom de l'auteur. Elle affiche les livres trouvés et renvoie aussi leur liste, pour pouvoir la réutiliser.

Exemple d'utilisation :

```python
# Utilisation
biblio = Bibliotheque()

biblio.ajouter_livre(Livre("1984", "George Orwell", "978-2070368228"))
biblio.ajouter_livre(Livre("La Ferme des animaux", "George Orwell", "978-2070375165"))
biblio.ajouter_livre(Livre("Le Petit Prince", "Antoine de Saint-Exupéry", "978-2070612758"))

alice = biblio.enregistrer_membre("Alice")   # reçoit l'ID 1
bob = biblio.enregistrer_membre("Bob")       # reçoit l'ID 2
biblio.afficher_membres()

biblio.emprunter_livre(alice.obtenir_id(), "978-2070368228")
biblio.emprunter_livre(bob.obtenir_id(), "978-2070368228")   # erreur : déjà emprunté
biblio.supprimer_livre("978-2070368228")                     # erreur : livre emprunté
biblio.emprunter_livre(3, "978-2070375165")                  # erreur : aucun membre n°3

biblio.afficher_livres_disponibles()
biblio.afficher_livres_membre(alice.obtenir_id())

biblio.rechercher_livre("ORWELL")   # majuscules ou minuscules : peu importe
biblio.rechercher_livre("petit")    # un morceau du titre suffit
biblio.rechercher_livre("Hugo")     # aucun résultat

biblio.retourner_livre(bob.obtenir_id(), "978-2070368228")   # erreur : Bob ne l'a pas emprunté
biblio.retourner_livre(alice.obtenir_id(), "978-2070368228")
biblio.afficher_livres_membre(alice.obtenir_id())
```

Ce programme affiche :

```
Livre ajouté : 1984
Livre ajouté : La Ferme des animaux
Livre ajouté : Le Petit Prince
Membre enregistré : Alice (membre n°1)
Membre enregistré : Bob (membre n°2)
Membres enregistrés :
- Alice (membre n°1)
- Bob (membre n°2)
Alice emprunte « 1984 ».
Erreur : « 1984 » est déjà emprunté.
Erreur : « 1984 » est emprunté, impossible de le supprimer.
Erreur : aucun membre n°3.
Livres disponibles :
- La Ferme des animaux par George Orwell (ISBN 978-2070375165) - disponible
- Le Petit Prince par Antoine de Saint-Exupéry (ISBN 978-2070612758) - disponible
Livres empruntés par Alice (membre n°1) :
- 1984 par George Orwell (ISBN 978-2070368228) - emprunté
Livres trouvés pour « ORWELL » :
- 1984 par George Orwell (ISBN 978-2070368228) - emprunté
- La Ferme des animaux par George Orwell (ISBN 978-2070375165) - disponible
Livres trouvés pour « petit » :
- Le Petit Prince par Antoine de Saint-Exupéry (ISBN 978-2070612758) - disponible
Aucun livre trouvé pour « Hugo ».
Erreur : Bob n'a pas emprunté « 1984 ».
Alice retourne « 1984 ».
Livres empruntés par Alice (membre n°1) :
(aucun)
```

echo "# Projet python 

Projet versionne avec Git --- Seance 1 TP.
## Fonctionnalites prevues
- Addition 
- Soustraction 
- Multiplication 
- Division securisee" > README.md


""" Calculatrice en ligne de commande - Version 1."""
 def add (a , b ) :
 """ Retourne la somme de a et b."""
 return a + b


 def subtract (a , b ) :
 """ Retourne la difference entre a et b."""
    return a - b 

    def multiply (a , b ) :
2 """ Retourne le produit de a par b."""
3   return a * b


def divide (a , b ) :
2 """ Retourne le quotient de a par b. Leve ValueError si b == 0."""
3 if b == 0:
4 raise ValueError ("La division par zero est interdite .")
5   return a / b
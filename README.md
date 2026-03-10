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


 """ Tests unitaires pour la calculatrice .""" 
 import pytest 
 import sys 

 sys . path . insert (0 , ’.. ’) 
 from calculatrice import add , subtract , multiply , divide 6 
 
 def test_add () : 
 assert add (2 , 3) == 5 
 assert add ( -1 , 1) == 0 
 assert add (0 , 0) == 0 
  
 def test_subtract () : 
 assert subtract (5 , 3) == 2 
  assert subtract (0 , 5) == -5 
 
 def test_multiply () : 
 assert multiply (3 , 4) == 12 
 assert multiply ( -2 , 3) == -6 


 def test_divide () : 
 assert divide (10 , 2) == 5.0 
 assert divide (7 , 2) == 3.5 
 
 def test_divide_zero () : 
 with pytest . raises ( ValueError ) : 
 divide (5 , 0) 




 ## Installation 
 
 ‘‘‘ bash 
 git clone https :// github . com / USER / calculatrice - git . git 
 cd calculatrice - git 
 pip install pytest 
 ‘‘‘ 
 
 ## Utilisation 
 ‘‘‘ python 
 from calculatrice import add , subtract , multiply , divide 13 
 print ( add (3 , 4) ) # 7 
 print ( divide (10 , 2) ) # 5.0 
 ‘‘‘ 

 ## Tests  
 ‘‘‘ bash 
 pytest tests / -v 
 ‘‘‘ 

## Structure du projet 

 calculatrice - git / 
 calculatrice . py # Fonctions principales 
 tests / # Tests unitaires 
 . gitignore # Fichiers exclus 



echo " venv / 
__pycache__ / 
*. pyc 
. env 
. pytest_cache / 
. coverage 
htmlcov / 
dist / 
*. egg - info / 
. DS_Store " >> . gitignore 


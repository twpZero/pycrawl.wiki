
# FAQ

## Fonctionalités
### Affichage
```
Le rendu est réalisé comment ?
```
Le main instancie un objet `Observer`,  
sa methode **notify** verifie chaque mot clé auquel vous êtes abonné,  
pour chaque mot clé elle fait appel à un objet hérité de `Display` (`DisplayConsole` ou `DisplayJson`).  
Ces objets possèdent les methodes :
* displayCategory
* displayUrl
* displaySeenUrl
* displayNotifiedUrl
* displaySeenNotifiedUrl

Ils permettent de choisir entre l'affichage texte, et la sortie json.  
Bien sûr vous pouvez créer votre classe et choisir votre `Display`.

### Format du fichier de conf
```
Pour la conf, c'est plus lisible si tu la gère en hash qu'en liste non ? [...]
Si tu veux supprimer un feed c'est mieux je trouve, apres c'est de l'esthétique.
Le dict est peut-etre plus simple à gérer que des sauts de lignes.
```
Effectivement la gestion par distionnaire peut permettre un affichage plus lisible.  
J'ai utilisé les listes pour aller au plus simple,  
l'ajout ou la suppression de sources n'ayant pas lieu souvent, j'ai gardé ce formalisme.  

De plus **vous pouvez generer le fichier de conf depuis le mode interactif de l'outil**.

## BUG / Ameliorations
### Gestion des pluriels dans les mots clefs.
```
Tu as des articles pour les mot-clef "attack" et "attacks" c'est voulu ?
```
Oui et non. Il est possible simplement de mettre en place une regex.  
Pour l'instant la recherche est `if word in list :`,  
il y a pour le moment peu de termes qui nececitent la  gestion du puriel.

Si vous pensez que c'est nécéssaire, **ouvrez une issue** ou contribuez.

###  Article dans plusieurs categories / Doublonage
```
Il ne devait pas y avoir un truc pour éviter que les articles apparaissent en double ?
Dans le json actuel, on a 2 entrée pour le meme article  mais avec un mot-clef différent.

ransomware	
0	"https://threatpost.com/oracle-weblogic-exploit-gandcrab-xmrig/144419/"
1	"https://www.cybersecurity-insiders.com/megacortex-ransomware-attacks-hit-corporate-networks/"
attacks	
0	"https://www.cybersecurity-insiders.com/megacortex-ransomware-attacks-hit-corporate-networks/"
```
Malheureusement comme c'est en mode dico  
chaque mot clé est associé à ses liens, donc un lien peux apparaitre dans plusieurs "boites",  
c'est difficile de l'en enlever parce que si tu t'abonne pas à l'autre mot clé ...  

Et du coup soit tu filtre par lien et tu affiche tous les mots cléfs mais tu va afficher 400fois le mot clé  
Soit tu affiche par mot clé et tu as le lien qui reviens plusieurs fois.  
Après tu peux l'enlever du second mot clé mais si la personne à pas lu le premier article elle passe à coté.

Dans la **version texte** tu as un **affichage spécial** pour dire qu'il apparait avec d'autres mots.  
```
[attack]
	 http://www.securityweek.com/kaspersky-analyzes-hacking-groups-homegrown-attack-tools/
	 https://www.cybersecurity-insiders.com/hong-kongs-amnesty-international-hit-by-chinas-apt-groups-cyber-attack/
	--
	 [attack, users, phishing, mobile] https://www.cybersecurity-insiders.com/phishing-attack-on-the-mobile-version-of-google-chrome-users/
	 [attack, phishing] https://www.scmagazine.com/home/security-news/phishing/further-details-on-wipro-phishing-attack-revealed/
	 [attack, ransomware] https://www.cybersecurity-insiders.com/norsk-hydro-ransomware-attack-costs-52-million/
	--

```
### Les Categories Vides
```
Faut-il afficher les categories vides
```
Devois de philo, vous avez deux heures.  
L'approche actuelle permet de voir tous les mots clés auquels on est abonné, c'est une question de gout.  

### Login.cgi
```
le login.cgi pointe vers du contenu qui n'est pas présent :disappointed:
```
La doc est auto générée par pydocs, je ne sais pas pourquoi ce login.cgi se comporte de cette façon.
##
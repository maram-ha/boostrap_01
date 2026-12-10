QB:
la balise header sert à spécifier un entete de la page
la balise main contient le contenu de la page
la balise section permet de diviser le contenu en plusieurs parties selon les sujets
la balise footer sert a afficher le partie inférieure de la page 
QC:
la balise meta viewport sert a adapter l'affichage d'une page web a la taille de l'ecran de l'appareil
QD:
m- pour les classes qui définissentmargin
p- pour les classes qui définissentpadding
t- pour les classes qui définissent margin-topoupadding-top
b- pour les classes qui définissent margin-bottomoupadding-bottom
s- (début) pour les classes qui définissent margin-leftou padding-leften LTR, margin-rightou padding-righten RTL
e- (fin) pour les classes qui définissent margin-rightou padding-righten LTR, margin-leftou padding-leften RTL
x- pour les classes qui définissent à la fois *-leftet*-right
y- pour les classes qui définissent à la fois *-topet*-bottom
QE:
la valeur de data-bs-target doit correspondre a l'identifiant id de la liste
la classe show apparait quand la liste est ouverte
Le design reste fonctionnel grâce au CSS Bootstrap.
La croix ne fonctionne plus./Le bouton ne peut plus afficher ou cacher la liste.Conclusion : JavaScript Bootstrap est nécessaire pour l'interactivité.
aria-label : donne un nom compréhensible aux lecteurs d'écran./aria-expanded : indique si la liste est ouverte (true) ou fermée (false).
<table border="3" width="60%" height="60%">
        <tr bgcolor=blue">
            <th>Critère</th> <th>CDN</th> <th>LOCAL</th>
        </tr>
        <tr>
            <td>Fonctionne sans Internet</td> <td>non</td> <td>oui</td> 
        </tr>
        <tr>
            <td>Taille du projet</td> <td></td> <td></td> 
        </tr>
        <tr>
            <td>Mise à jour de Bootstrap</td> <td></td> <td></td> 
        </tr>
        <tr>
            <td>Cas où je le choisirais</td> <td></td> <td></td> 
        </tr>
    </table>
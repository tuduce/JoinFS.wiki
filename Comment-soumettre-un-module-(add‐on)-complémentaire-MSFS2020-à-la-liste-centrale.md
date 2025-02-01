
Depuis la version 3.2.24 de JoinFS, la liste des modules complémentaires de MSFS2020 Marketplace n'est plus préintégrée dans le code, mais configurée à partir d'un fichier externe. Ce fichier est téléchargé à partir du référentiel source à chaque démarrage de JoinFS.

Pour ajouter un nouveau module complémentaire à la liste, veuillez suivre les instructions ci-dessous pour collecter les données nécessaires :

1. Lancez MSFS-2020

2. Activez le mode Développement :

![ecranab](https://imaginairvirtuel.qc.ca/download/tutogeorges/Ecran00frab.png)

3. Démarrez un vol libre

4. Ouvrez "Aircraft Selector" à partir du menu "Tools" :

<img width="382" alt="open_acsel" src="https://github.com/user-attachments/assets/6236b904-bb2e-47e8-b445-cc59487b6f3a" />

5. Filtrez votre module complémentaire (par exemple, le FN-333 riviera) :
<img width="335" alt="Sélecteur d'aéronefs" src="https://github.com/user-attachments/assets/8d760d13-82c3-4369-bdd3-83c8cff36119" />

6. Prenez une capture d'écran (comme ci-dessus). Assurez-vous que le texte est clairement lisible et sans ambiguïté.

7. Envoyez-nous les données :

a. Sois juste la capture d'écran du sélecteur d'aéronefs, et nous nous occuperons du reste.

OU

b. Remplissez un tableau Excel avec les données suivantes :

`Add-On Name` [+] `Title from aircraft Selector` [+] `Add-On Publisher` [+] `Aircraft Type` [+] `Livery / Variation` [+] `0` [+] `TypeRole`

Remarques sur chaque colonne :
1. `Add-On Name` dois être le même pour toutes les entrées du même Add-On
2. `Title` du "Aircraft Selector" doit être EXACT. Sinon, l'Add-On ne se chargera pas
3. `Add-On publisher` Vous pouvez également le trouver dans le sélecteur d'avion, en caractères bleus.
4. `Aircraft type`, par exemple A340, C-160 Transall, etc.
5. `Livery / Variation`, par exemple Lufthansa, Skis, ou « default » si aucun ne s'applique.
6. juste `0`.
7. `TypeRole`. L'un des éléments suivants :
`SingleProp`
`TwinProp`
`Airliner`
`Rotorcraft`
`Glider`
`Fighter`
`Bomber`
`FourProp`

Notez que seuls `Title` et `TypeRole` doivent correspondre exactement à la fenêtre de sélection d'aéronefs et à la liste TypeRole ci-dessus. Le reste peut être fait pour de meilleurs résultats.

`[+]` Est ce que nous utilisons comme séparateur. Si vous nous envoyez un fichier CSV ou Excel, nous pouvons également l'utiliser.

Le FN-333 Riviera dans l'exemple d'image ci-dessus donnera par exemple ce texte :

`MND FN-333 Riviera[+]Nardi FN-333 Riviera I-SIAU[+]Nardi[+]FN-333 Riviera[+]Rouge, noir et gris[+]0[+]SingleProp`

`MND FN-333 Riviera[+]Nardi FN-333 Riviera N914NS[+]Nardi[+]FN-333 Riviera[+]Rouge et jaune[+]0[+]SingleProp`

`MND FN-333 Riviera[+]Nardi FN-333 Riviera N918NS[+]Nardi[+]FN-333 Riviera[+]Bleu et jaune[+]0[+]SingleProp`

`MND FN-333 Riviera[+]Nardi FN-333 Riviera N95DR[+]Nardi[+]FN-333 Riviera[+]Violet et orange[+]0[+]SingleProp`

`MND FN-333 Riviera[+]Nardi FN-333 Riviera OO-HAR[+]Nardi[+]FN-333 Riviera[+]Bleu, noir et gris[+]0[+]SingleProp`


***

**Informations complémentaires :**

Avant de poursuivre, veuillez noter que la méthode que nous décrirons ci-dessous n'est pas utilisable pour des addons provenant de "MarketPlace", elle se limite uniquement aux addons provenant d'autres plateformes de vente (ex. : simMarket, Justflight, aérosoft, etc.). Bref ! Si votre addon provient de "MarketPlace" vous devez privilégier pour une bonne partie la méthode suggérée plus haut.

Si vous avez plusieurs addons à traiter et à soumettre, pour vous aider à constituer rapidement votre tableau, il est possible également d'utiliser les informations contenues dans le fichier texte "models - Microsoft Flight Simulator 2020.txt" généré pas JoinFS-FS2020 lors d'une recherche dans votre dossier "Community" (si le addon n'a pas été acheté chez "MarketPlace"). 

Il est situé sur votre ordinateur à l'emplacement suivant "C:\user\[NAME_SESSION_WINDOWS]\**AppData\Local\JoinFS-FS2020**"

1. Dans ce cas, nous vous suggérons de faire une copie de ce fichier texte dans un dossier de travail sur votre ordinateur et ouvrir ce fichier avec Windows Notepad.
Chaque ligne de ce fichier contient les informations suivantes de tous vos addons comme ci-dessous.

|`Title from aircraft Selector` | `Add-On Publisher` | `Aircraft Type` | `Livery / Variation` | `0` | `TypeRole` | `0` |

**Notez ici qu'il manque uniquement `Add-On Name`** doit être le même pour toutes les entrées du même Add-On, qui devra être ajouté ainsi que le | `0` | en trop à la fin de la ligne. De plus, le caractère "|" sert de séparateur et devra être remplacé en final par "[+]".

2. Pour ce faire, il vous faudra supprimer les addons non pertinent à votre soumission ou si vous préférez copier-coller uniquement les addons que vous souhaitez soumettre dans un autre fichier texte de travail et y ajouter une première ligne qui constituera votre en-tête (voir image ci-dessous)

![ecran001fr](https://imaginairvirtuel.qc.ca/download/tutogeorges/Ecran01fr.PNG)

3. Vous pourrez construire votre tableau en ouvrant ce fichier texte avec Excel, devant la fenêtre "Assistant d'importation de texte - Étape 1", cochez "Delimité" et "Mes données ont des en-têtes"

![ecran03fr]( https://imaginairvirtuel.qc.ca/download/tutogeorges/Ecran03fr.PNG)

4. À l'étape 2, cocher "Autre" seulement et insérer le caractère séparateur "|" pour établir vos colonnes et à l'étape 3, cocher "Text" pour indiquer le format de donnée de colonne.

![ecran04fr]( https://imaginairvirtuel.qc.ca/download/tutogeorges/Ecran04fr.PNG)

5. Dans Excel, ajouter la colonne manquante "Add-On Name" et compléter toutes les entrées du même nom d'Add-On. Supprimer la colonne "H" contenant "0".

![ecran06fr](https://imaginairvirtuel.qc.ca/download/tutogeorges/Ecran06fr.PNG)

6. Puis, une fois que votre tableau est complété, dans Excel, effectuez un "Enregistrer sous",  puis sélectionnez "Type" : CSV (séparateur: point-virgule).

7. Ouvrez le fichier CSV avec Windows Notepad et remplacez-les point-virgule ";" par les caractères suivants "[+]" et voilà le tour est joué, tout est fin prêt pour transmettre.
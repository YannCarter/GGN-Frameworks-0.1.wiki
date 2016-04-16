# Installer la base donnée

Allez dans la racine puis ouvrez le dossier `./Cores` , ouvrez le fichier `ggn_core.sql`. 
Ce fichier contient la base de donnée, copiez le contenu et rendez-vous dans PHPMyAdmin pour créer votre base de donnée par exemple `ggn_core`. Coller le contenu du fichier `./Cores/ggn_core.sql` dans le champs présent dans l'onglet `SQL` apres que vous ayez ouvert la base de donnée dans votre interface de PHPMyAdmin.

Vous avez donc installé la base de donnée.

> NB : Vous n’êtes pas obligé d'installer la base de donnée pour commencer à utiliser GGN Frameworks, du moins tant que vous ne n'interrogez pas la base de donnée.



# Faire Booter votre site sur une page

### Tout d'abord créez votre page. 

Pour exemple créons une page sous l'`ARC HTML` (ARC est le nom des fragments du registre, cela permet définir un fichier de rendu pour un type de fichier demandé depuis l'URI dont la source reel est contenu dans un dossier sur votre serveur. Soit l'`ARC HTML` ouvre tous les fichiers contenu dans le dossier `./html` en respectant l'architecture des dossier contenu dans `./html` de la racine et ont pour extension `.html.php`).
Ainsi ouvrons le dossier `./html` créons un fichier `test.html.php` qui sera accessible via l'url `www.exemple.com/ggn_folder/test.html`, pas de `.php`à la fin pour l'URL.

### Paramétrez le "BootOn"

Accédez au dossier suivant `./cores/system/storages/data/ggn.core/variables/natives/` puis le fichier `.DAT.BootOn.ggn-storage.php`, vous obtiendrez le code suivant : 
`{"header":{"name":"Gougnon Core Storages","version":"0.1","versionUpdate":"0.1.150218.1549"},"option":{"row":1,"column":["VALUE","COMMENT","TIME","AVAILABLE"]},"data":[[false,"URL de démarrage du site",1433853369,1]],"footer":{"time":1433853369}}`

Remplacez le `false` dans le code suivant : 

`..."data":[[false,"URL de démarrage du site",1433853369,1]]...`

par 

`"{%HTTP_HOST%}test.html"`

Ainsi vous accédez directement à `test.html` contenu dans `./html` de la racine de GGN


//YannCarter
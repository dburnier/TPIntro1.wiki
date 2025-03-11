Welcome to the TPIntro1 wiki!

## How to add video in GitHub wiki ?

Selon https://ardalis.com/how-to-embed-youtube-video-in-github-readme-markdown :

### 1. ID de l'exemple de vidéos sur Youtube : 
ID fourni pour le partage depuis le [channel Youtube d'e-puck2 Mobots at EPFL](https://studio.youtube.com/channel/UC9kgvgXxVFPZZdcLXPgFQ1g) : **-hsSg_z3EZE**


- https://youtu.be/-hsSg_z3EZE -> https://www.youtube.com/watch?v=-hsSg_z3EZE
- https://www.yout-ube.com/watch?v=-hsSg_z3EZE -> https://www.youtube-nocookie.com/embed/-hsSg_z3EZE?playlist=-hsSg_z3EZE&autoplay=1&iv_load_policy=3&loop=1&start=
https://www.youtube.com/watch_embed?v=-hsSg_z3EZE

### 2. Exemples d'utilisation :
Image de la vidéo - lien vidéo

2 exemples où la vidéo n'est pas ouverte en plein écran :

[<img src="https://i.ytimg.com/vi/-hsSg_z3EZE/0.jpg" width="50%">](https://youtu.be/-hsSg_z3EZE "0.jpg - https://youtu.be/-hsSg_z3EZE")[<img src="https://i.ytimg.com/vi/-hsSg_z3EZE/1.jpg" width="50%">](https://www.youtube.com/watch?v=-hsSg_z3EZE "1.jpg - https://www.youtube.com/watch?v=-hsSg_z3EZE")

2 exemples où la vidéo est ouverte en plein écran :

[<img src="https://i.ytimg.com/vi/-hsSg_z3EZE/2.jpg" width="50%">](https://www.yout-ube.com/watch?v=-hsSg_z3EZE "2.jpg - https://www.yout-ube.com/watch?v=-hsSg_z3EZE")[<img src="https://i.ytimg.com/vi/-hsSg_z3EZE/3.jpg" width="50%">](https://www.youtube-nocookie.com/embed/-hsSg_z3EZE "3.jpg - https://www.youtube-nocookie.com/embed/-hsSg_z3EZE")

2 exemples avec les mêmes lien de vidéo que précédemment, s'ouvrant en plein écran, mais avec des images de meilleures qualités :

[<img src="https://i.ytimg.com/vi/-hsSg_z3EZE/maxresdefault.jpg" width="50%">](https://www.yout-ube.com/watch?v=-hsSg_z3EZE "maxresdefault.jpg - https://www.yout-ube.com/watch?v=-hsSg_z3EZE")[<img src="https://i.ytimg.com/vi/-hsSg_z3EZE/hqdefault.jpg" width="50%">](https://www.youtube-nocookie.com/embed/-hsSg_z3EZE "hqdefault.jpg - https://www.youtube-nocookie.com/embed/-hsSg_z3EZE")

1 exemple utilisant les fichiers locaux du wiki et mais qui n'ouvre pas la vidéo mais la télécharge

[<img src="pictures/boxing_e-puck2.png" width="50%">](movies/e-puck2_box-480p.mov "pictures/boxing_e-puck2.png - movies/e-puck2_box-480p.mov")

### 3. Liens d'images différents
Utilisation de https://img.youtube.com/vi au lieu de https://i.ytimg.com/vi

[<img src="https://img.youtube.com/vi/-hsSg_z3EZE/maxresdefault.jpg" width="50%">][<img src="https://img.youtube.com/vi/-hsSg_z3EZE/hqdefault.jpg" width="50%">]

### 4. Choix le meilleur
Selon les divers essis ci-dessus, le mieux est d'utiliser les liens vidéos ouvrant en plein écran et le format d'image **maxresdefault**, soit :

[<img src="https://img.youtube.com/vi/-hsSg_z3EZE/maxresdefault.jpg" width="50%">](https://www.yout-ube.com/watch?v=-hsSg_z3EZE "img.youtube.com/vi/maxresdefault.jpg - https://www.yout-ube.com/watch?v=-hsSg_z3EZE")

### 5. Autres variantes
Selon https://ardalis.com/how-to-embed-youtube-video-in-github-readme-markdown/:

Je ne vois pas l'info **Selon Ardalis** apparaître, donc pas intéressant.

[![Selon Ardalis](http://img.youtube.com/vi/-hsSg_z3EZE/maxresdefault.jpg)](https://www.yout-ube.com/watch?v=-hsSg_z3EZE)

Selon https://www.geeksforgeeks.org/how-to-embed-a-video-into-github-readme-md/

Cela télécharge la vidéo au lieu de la mettre en plein écran et à nouveau l'information **Selon ...** n'apparaît pas. A vérifier si dans un README d'un repo, et non pas un wiki, cela changerait quelque chose

[![Selon Geeks for Geek, mais pour un repo et non pas un wiki](https://raw.githubusercontent.com/dburnier/TPIntro1/test_video/pictures/boxing_e-puck2.png)](https://raw.githubusercontent.com/dburnier/TPIntro1/test_video/movies/e-puck2_box-480p.mp4)

Hélas cela télécharge aussi au lieu d'afficher !!

### 6. Essai depuis Google Drive
Il faut récupérer les liens d'uune image et d'une vidéo.
Pour une image, j'obtiens un lien du genre :
- https://drive.google.com/file/d/16_CKQHyI6GeC3Z_STxOzXteuq-Wl2zxA/view?usp=drive_link

Selon https://gist.github.com/evansims/f23e2f49e3d4be793038, pour pouvoir afficher cette image dans git, il faut utiliser l'ID **16_CKQHyI6GeC3Z_STxOzXteuq-Wl2zxA** de la manière suivante :
- <img src="https://lh3.googleusercontent.com/d/16_CKQHyI6GeC3Z_STxOzXteuq-Wl2zxA" width="50%">

Ce qui donnera pour la vidéo incrustée :

[<img src="https://lh3.googleusercontent.com/d/16_CKQHyI6GeC3Z_STxOzXteuq-Wl2zxA" width="50%">](https://drive.google.com/file/d/1a7s0T6B4IcagIE4oaADu7YprsjMd6wX6/view "Everything from Google Drive")

### 7. En conclusion
Il est donc possible dans un README ou un wiki de GitHub d'incruster une image pointant sur une vidéo, avec un message affiché en passant le curseur sur l'image.

Pour une image et une vidéo stockée aussi bien sur un Google Drive que sur Youtube, il suffit d'utiliser les liens retourné par le partage de ces deux clouds.

Stockées sur un git, cela est aussi possible, sauf que la vidéo ne sera pas affichée mais juste téléchargée, ce qui est moins pratique.

Il faut donc juste voir si c'est plus intéresant de travailler avec Google Drive ou Youtube, tous deux permettant de se passer de compte Google pour les afficher, les liens de partage étant suffisant si le partage est totalement ouvert, sans être obligatoirement publiques.
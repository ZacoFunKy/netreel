# NetReel

Lecteur IPTV pour Android TV, téléphone et tablette Android. L'appli ne fournit aucune chaîne, aucun film et aucun abonnement.

## Télécharger

- **Télé ou box Android TV** : [NetReel.apk](https://github.com/ZacoFunKy/netreel/releases/latest/download/NetReel.apk)
- **Téléphone ou tablette Android** : [NetReel-mobile.apk](https://github.com/ZacoFunKy/netreel/releases/download/mobile/NetReel-mobile.apk)

## Mises à jour

Ce dépôt ne sert qu'à distribuer l'appli et ses mises à jour, dans la rubrique [Releases](../../releases). Chaque version pour la télé contient :

- `NetReel.apk` : l'appli, pour box Android TV ARM 32 bits (Android 6 ou plus récent) ;
- `version.json` : le numéro de version et l'empreinte du fichier, lus par l'appli.

Les versions pour téléphone et tablette s'appellent « NetReel mobile », avec leur propre fichier `mobile.json`. Les deux applis sont indépendantes : aucune ne peut installer l'autre.

Une fois installée, l'appli trouve seule les versions suivantes. Elle refuse tout fichier incomplet ou signé avec une autre clé.

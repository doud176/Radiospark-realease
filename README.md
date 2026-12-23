# Radiospark Docker 0.1

[Télécharger l’installateur Windows x64](https://github.com/doud176/Radiospark-realease/releases/download/v0.1/Radiospark-Docker-0.1-windows-x64.exe)

L’EXE est autonome. Il embarque WSL2, le moteur Docker dédié, Radiospark et PostgreSQL. L’installation et l’activation peuvent se faire hors connexion.

## Installation

1. Utilisez Windows x64, Windows 10 22H2 ou une version prise en charge plus récente, avec la virtualisation activée, .NET Framework 4.8, un compte administrateur et un volume NTFS entièrement chiffré par BitLocker. Prévoyez au moins 35 Gio disponibles sur le volume d’installation.
2. Lancez l’EXE, choisissez la langue et cliquez sur **Préparer ce poste**. Gardez le port HTTPS 8443 s’il est disponible. Si l’assistant vous le demande, redémarrez ou déconnectez-vous, reconnectez-vous avec le même compte Windows, puis rouvrez l’assistant.
3. Sélectionnez **Initialiser le serveur** et saisissez deux fois le mot de passe administrateur.
4. Cliquez sur **Activer dans le navigateur**. Transmettez l’identifiant machine complet à l’éditeur, puis importez le fichier .lic reçu ou collez son contenu. Vous pouvez effectuer cette étape plus tard.
5. Ouvrez **Radiospark** depuis le menu Démarrer. Le lanceur attend que le serveur HTTPS réponde avant d’ouvrir le navigateur. Le menu **Maintenance** permet de redémarrer le serveur, de copier un diagnostic ou de désinstaller.

Cette préversion est destinée aux essais Windows. Le parcours complet sur un PC vierge reste à vérifier. L’EXE est sans signature Authenticode.

## English

Download the Windows x64 installer from the link above. Use a supported x64 Windows PC with virtualization, .NET Framework 4.8, administrator access, at least 35 GiB of free space, and an NTFS volume fully encrypted by BitLocker. Open setup, select a language, and choose **Prepare this computer**. When prompted, restart or sign out and return using the same account. Initialize the server, confirm the administrator password, then **Activate in browser** when your .lic file is available. Use **Radiospark** in the Start menu for daily access and maintenance. A full clean-machine trial remains to be done.

## Intégrité du fichier · File integrity

Comparez le résultat avec l’empreinte SHA-256 ci-dessous.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Radiospark-Docker-0.1-windows-x64.exe"
~~~

~~~text
a3f15700e80a0555578b18cd75cc51067c0520fe096ecc112bc05372ae977717
~~~

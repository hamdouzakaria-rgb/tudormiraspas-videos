# Méthode de production 100 % cloud — Tu Dormiras Pas (règle de l'utilisateur, 4/12/2026)

Le PC de l'utilisateur est souvent ÉTEINT. Toute production, modification ou publication tourne dans le cloud, sans le PC et sans l'utilisateur.

## Sources
- Moteur de montage : dépôt GitHub PRIVÉ `hamdouzakaria-rgb/tudormiraspas-moteur` (moteur.zip + INSTALLER.md). add_repo (access read), cloner, dézipper dans /home/claude, polices dans ~/.fonts + fc-cache, pip pycairo numpy scipy pillow, `apt-get install -y espeak-ng`.
  JAMAIS chercher le moteur sur le PC (il existe un faux dossier `Téléchargements\DOCS TUDORMIRASPAS` qui ne contient que « 1 - Skill » : l'ignorer). Le vrai dossier d'archive du PC est `C:\Users\hamdo\Desktop\DOCS TUDORMIRASPAS` (Bureau).
- Scripts et règles : outil Projects (projet Content Creator) si disponible, sinon dossier `docs/` de la branche `stock`.
- Photos (vérifié le 4/12 à 12 h depuis le cloud) :
  - ✅ Wikimedia Commons : API commons.wikimedia.org/w/api.php (recherche) + upload.wikimedia.org (fichiers). Toujours un User-Agent « TuDormirasPasBot/1.0 (https://github.com/hamdouzakaria-rgb) », 1 requête/seconde max ; si 429 : attendre 60 s puis reprendre (le 429 du 3/12 était une limite temporaire).
  - ✅ Unsplash : connecteur Unsplash (search_photos, download_asset) ou images.unsplash.com.
  - ✅ Pexels : fichiers images.pexels.com OK ; recherche pexels.com bloquée (anti-robot) → passer par WebSearch « site:pexels.com … » pour trouver les liens, puis télécharger le fichier direct.
  - ❌ bloqués : en.wikipedia.org / fr.wikipedia.org (API), Openverse, NASA, Pixabay, Flickr, archive.org, Library of Congress, National Archives, IWM, Europeana, Google Fonts, huggingface.
  - Images IA ElevenLabs : INTERDITES (ElevenLabs = voix seulement).

## Déroulé (économie de crédits ElevenLabs)
1. APERÇU : montage complet avec la voix robot gratuite (espeak-ng, voix fr, vitesse ≈ 165) → version Facebook d'aperçu envoyée (SendUserFile) avec la mention « APERÇU voix robot ». Aucun crédit dépensé.
2. Attendre l'OK de l'utilisateur dans la conversation (par vidéo : OK / à corriger + remarques). Corriger et renvoyer l'aperçu si besoin.
3. FINALE (seulement après OK) : voix ElevenLabs Lucie (LFtQZWdaqmvamcTNGpwl), 1 seule génération, account_get_usage avant ; re-caler le montage sur la vraie voix → rendu → deliver.sh → miniature pro → fiche (titres, descriptions, tags, hashtags).
4. STOCKAGE : dossier `<sujet>/` sur la branche `stock` (facebook.mp4, youtube.mp4, miniature.jpg, fiche.txt) + ligne dans `A-ARCHIVER-SUR-PC.txt`. Proposer les créneaux ; programmer la publication (tâche cloud, requires_local_device false) seulement après l'OK + l'heure de l'utilisateur.
5. COPIE SUR LE PC : seulement quand le PC répond (conversation du projet ouverte avec l'app Claude). Copier dans `C:\Users\hamdo\Desktop\DOCS TUDORMIRASPAS\` (2 - Videos, 3 - Miniatures, 6 - Fiches videos), vérifier, puis retirer de `stock` les dossiers déjà publiés et archivés.

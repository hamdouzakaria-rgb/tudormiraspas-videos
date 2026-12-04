# Méthode de production 100 % cloud — Tu Dormiras Pas (règle de l'utilisateur, 4/12/2026)

Le PC de l'utilisateur est souvent ÉTEINT et il SUPPRIME ses conversations. Toute production, modification ou publication tourne dans le cloud, sans le PC.

## Conversations (règle de l'utilisateur)
- Une production programmée = une tâche `create_trigger` (session neuve, `requires_local_device: false`) : elle démarre seule à l'heure prévue, même si la conversation d'origine a été supprimée. Jamais `send_later` ni session persistante (elles meurent avec la conversation : « auto_disabled_session_gone »).
- La conversation ouverte par la tâche est celle où tout se passe : aperçu → OK de l'utilisateur → voix ElevenLabs → vidéo finale → OK + date → publication programmée. L'utilisateur répond DANS cette conversation et ne doit pas la supprimer avant que la publication soit programmée.
- Documents du projet Content Creator : les lire/écrire avec l'outil Projects s'il est disponible ; sinon utiliser les copies de `docs/` (dépôt `tudormiraspas-moteur`, branche main) et noter dans le message final ce qui doit être reporté dans le projet.

## Sources
- Moteur de montage : dépôt GitHub PRIVÉ `hamdouzakaria-rgb/tudormiraspas-moteur` (moteur.zip + README.md = installation). add_repo (access read), cloner, suivre le README. Testé le 4/12 à 14 h 15 dans une session neuve : moteur, polices, pycairo/numpy/scipy/pillow, ffmpeg, espeak-ng (voix robot fr) et rembg (modèle u2net téléchargé depuis github.com) fonctionnent.
  - Agrandissement FSRCNN : le modèle externe est bloqué (403) → agrandir avec PIL Lanczos + accentuation légère.
  - JAMAIS chercher le moteur sur le PC. Il existe un faux dossier `Téléchargements\DOCS TUDORMIRASPAS` (seulement « 1 - Skill ») : l'ignorer. Le vrai dossier d'archive du PC est `C:\Users\hamdo\Desktop\DOCS TUDORMIRASPAS` (Bureau).
- Scripts du lot du 3/12 : doc projet `claude/lot-2026-12-03-scripts.md`, copie de secours `docs/lot-2026-12-03-scripts-restants.md`.
- Photos (testé le 4/12 à 14 h depuis le cloud, domaines ajoutés par l'utilisateur) :
  - ✅ **Openverse** `https://api.openverse.org/v1/images/?q=<mots EN>&license_type=commercial&page_size=20` — source principale de recherche (indexe Wikimedia Commons + Flickr) ; télécharger l'URL `url` du résultat (souvent upload.wikimedia.org / live.staticflickr.com) ; noter `creator` + `license` pour les crédits.
  - ✅ **NASA** `https://images-api.nasa.gov/search?q=<mots>&media_type=image` (domaine public) + images-assets.nasa.gov.
  - ✅ **archive.org** (photos historiques, vérifier la licence).
  - ✅ **Unsplash** (connecteur : search_photos / download_asset).
  - ✅ **Pexels** : fichiers images.pexels.com OK ; la recherche pexels.com est bloquée (anti-robot) → WebSearch « site:pexels.com <mots> » puis fichier direct.
  - ⚠️ **Wikimedia Commons / Wikipédia API** : souvent 429 depuis le cloud (limite de leur côté). User-Agent « TuDormirasPasBot/1.0 (https://github.com/hamdouzakaria-rgb) », 1 requête/s ; si 429 → passer par Openverse. upload.wikimedia.org (fichiers) répond.
  - ❌ Google Fonts, huggingface, Pixabay, Flickr API, IWM, Europeana, Archives US. Images IA ElevenLabs : INTERDITES (ElevenLabs = voix seulement).

## Déroulé (économie de crédits ElevenLabs)
1. APERÇU : montage complet calé sur la voix robot gratuite (`espeak-ng -v fr -s 165`) → envoyer (SendUserFile) la **miniature** + le **MP4 YouTube** d'aperçu, mention « APERÇU voix robot ». Aucun crédit dépensé.
2. Attendre l'OK de l'utilisateur dans la conversation (par vidéo : OK / à corriger + remarques). Corriger et renvoyer si besoin.
3. FINALE (seulement après OK) : voix ElevenLabs Lucie (LFtQZWdaqmvamcTNGpwl, eleven_v4, 1 seule génération, account_get_usage avant) ; re-caler le montage sur la vraie voix → rendu → deliver.sh → miniature → fiche (titres, descriptions, tags, hashtags) → renvoyer miniature + MP4 YouTube final.
4. Après l'OK final + la date : dossier `<sujet>/` sur la branche `stock` du dépôt public `tudormiraspas-videos` (facebook.mp4, youtube.mp4, miniature.jpg, fiche.txt) + ligne dans `A-ARCHIVER-SUR-PC.txt`, puis tâche de publication cloud (`requires_local_device: false`) à la date choisie.
5. COPIE SUR LE PC : dès qu'une conversation du projet tourne avec le PC allumé : copier dans `C:\Users\hamdo\Desktop\DOCS TUDORMIRASPAS\` — `2 - Videos\Facebook|YouTube|TikTok`, `3 - Miniatures`, `4 - Voix`, `6 - Fiches videos` — vérifier, puis retirer de `stock` les dossiers déjà publiés et archivés.

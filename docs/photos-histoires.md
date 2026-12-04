# Photos-histoires Facebook — 5 par jour (règle de l'utilisateur, 4/12/2026)

En plus des 4 photos habituelles (3 annonces de vidéo + 1 programme du jour), la page Facebook « Tu Dormiras Pas » publie **5 photos-histoires par jour** à **9 h 10, 11 h 10, 14 h 10, 16 h 10, 19 h 10** (heure du Maroc = UTC).
Jamais YouTube, jamais TikTok : Facebook seulement (page 111423264646859).

## Le format
- Image **1080 × 1350** (4:5, fil Facebook), JPEG < 4 Mo, une VRAIE photo plein cadre du sujet (sources de docs/METHODE-CLOUD.md : Openverse, NASA, archive.org, Unsplash, fichiers Pexels, Wikimedia), étalonnage de la charte (claude/miniatures.md) : cadre rouge + filet crème, bandeau bas « TU DORMIRAS PAS · HISTOIRES VRAIES », logo en bas à droite.
- **Sur l'image, l'histoire** : un titre accroche en 2 lignes (Anton, relief) + 3 à 5 lignes courtes qui racontent l'histoire (début → rebondissement → chute), lisibles sur téléphone (corps ≥ 40 px, fond assombri ou bandeau derrière le texte). Pas de mur de texte.
- **Légende Facebook** : l'histoire racontée en 500–900 caractères (accroche choc dans la 1re phrase, un fait surprenant, une chute), puis « ▶️ La vidéo complète : <lien YouTube> », puis 5–8 hashtags (#TuDormirasPas #HistoireVraie …). Faits identiques à ceux de la vidéo (fiche / script), rien d'inventé.
- Jamais la même photo que la miniature ou la vidéo si une autre existe ; aucun visage réel reconnaissable (sauf photos fournies par l'utilisateur, ex. Hamza) ; jamais de visage d'enfant ; aucune image choquante ; aucun symbole nazi.
- Les 5 histoires d'un même jour : 5 vidéos différentes, thèmes variés (cyber / crime / guerre / France / incroyable mais vrai).

## Validation (règle du 4/12 14 h 33 : PAS DE RÉPONSE = OK)
1. Tâche quotidienne à 20 h 40 : prépare les 5 photos-histoires du LENDEMAIN, pousse les images sur la branche `stock` du dépôt public (`photos/<AAAA-MM-JJ>/1.jpg … 5.jpg`), puis les PROGRAMME tout de suite sur Facebook : Windsor `execute_action` connector `facebook_organic`, action `create_photo_post`, account `111423264646859`, params `{image_url: <raw GitHub avec SHA>, caption: <légende>, scheduled_publish_time: "<AAAA-MM-JJ>T09:10:00Z"}` (puis 11:10, 14:10, 16:10, 19:10).
2. Elle envoie ensuite à l'utilisateur les 5 images + légendes + créneaux : « Programmées. Sans réponse de ta part, elles partent aux heures prévues. Réponds pour corriger ou retirer une photo. »
3. Si l'utilisateur répond avec une correction ou un refus : supprimer le post programmé concerné (`delete_post`, post_id = 111423264646859_<id photo>, ou `list_scheduled_posts` pour le retrouver) et, s'il s'agit d'une correction, reprogrammer la version corrigée au même créneau (au moins 10 min à l'avance ; sinon le lendemain même heure). Pas de réponse = rien à faire : les photos partent.
4. Noter dans `photos/UTILISEES.txt` (branche stock) : date | créneau | sujet | id photo/post renvoyé (et « retirée » si l'utilisateur l'a refusée). Mettre à jour le planning (artifact « TuDormirasPas Calendar ») et claude/journal-publications.md.
5. Copie sur le PC (quand il est allumé) : `C:\Users\hamdo\Desktop\DOCS TUDORMIRASPAS\5 - Photos generees\Photos-histoires\<AAAA-MM-JJ>\`.

## Ordre des sujets : d'abord les vidéos DÉJÀ publiées (de la plus ancienne à la plus récente)
Prendre les 5 premières pas encore dans photos/UTILISEES.txt. Après la liste, continuer avec chaque nouvelle vidéo publiée (journal des publications).
1. Pablo Escobar, la vraie histoire — https://youtu.be/0xCqDrb5ISs
2. El Chapo, la vraie histoire — https://youtu.be/gZn97lCnkyQ
3. Cyberguerre : les 6 armes — https://youtu.be/IIpmS18HLeM
4. Bitcoin : le mystère Satoshi Nakamoto — https://youtu.be/mV_GEus9MVM
5. Braquage numérique de la banque du Bangladesh — https://youtu.be/552B1RW4RZ0
6. Silk Road, l'Amazon de la drogue — https://youtu.be/TO9npuJfF1g
7. Opération Mincemeat, le cadavre qui a trompé Hitler — https://youtu.be/_IBnfshadYk
8. Braquage du Louvre, les joyaux de la Couronne — https://youtu.be/YAAJ0d0iC0k
9. Petrov, l'homme qui a évité la guerre nucléaire — https://youtu.be/jmB0kCdXJws
10. Les deux Corées — https://youtu.be/SWsqdqsoNwM
11. Soudan, coupé en deux puis déchiré — https://youtu.be/9NT4hJZZ4Xc
12. Sahara, le veto qui a aidé le Maroc (MINURSO) — https://youtu.be/KXbbi9cXN_o
13. CAN 2025, Maroc champion sur tapis vert — https://youtu.be/uxLH2rIVb6o
14. CAN 2025, le TAS rend le titre au Sénégal — https://youtu.be/6xrRUvGwzzY
15. Houthis — https://youtu.be/GsEHx00Wj_c
16. Iran, la facture de 48 milliards — https://youtu.be/gE-u_K-XlUY
17. IA 2030, ton métier va-t-il changer — https://youtu.be/ZoF7clKdofE
18. Hansa, le dark web dirigé par la police — https://youtu.be/SiKt7ReTzas
19. Vol de 243 millions en bitcoin — https://youtu.be/IXlS9pSUbu8
20. Inde–Pakistan, le Cachemire — https://youtu.be/ib7eYzNe438
21. MH370, disparu dans le ciel — https://youtu.be/FRts85p3G58
22. Hamza Bendelladj, le hacker souriant — https://youtu.be/zmz_KZuzlks
23. Calendrier 1582, les 10 jours effacés — https://youtu.be/7ZHTb_64Izg
24. Dagen H, la Suède change de côté — https://youtu.be/j4fe2nTub78
25. La guerre du cochon — https://youtu.be/D6wG2_kZDho
26. Armées 2026, classement mondial — https://youtu.be/K98LWDXnplM
27. Frontières absurdes — https://youtu.be/xxUER7J0D9Q
28. Stations fantômes du métro de Paris — https://youtu.be/aa97LgvPU_E
29. Magie noire, les croyances du monde — https://youtu.be/3zMmER9cTFo
30. Anonymous contre la Russie — https://youtu.be/IpcWNWVdiFg
31. Everest, le toit du monde — https://youtu.be/sifMsLBhm1k
32. SNLE, le sous-marin français caché — https://youtu.be/qumFmq7qM5I
33. Garbo, l'espion qui a trompé Hitler — https://youtu.be/5jOD8SeDIfs
34. Mur de Berlin, une ville coupée en une nuit — https://youtu.be/Pk0pCNesUxw
Faits : fiche de chaque vidéo (Bureau\DOCS TUDORMIRASPAS\6 - Fiches videos, quand le PC est allumé), docs du projet (claude/historique-sujets.md, claude/journal-publications.md), sinon transcription de la vidéo YouTube (vidIQ vidiq_video_transcript) + vérification web.

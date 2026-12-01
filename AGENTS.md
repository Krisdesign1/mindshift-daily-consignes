# Consignes de production MindShift Daily

Ces consignes s’appliquent aux projets MindShift Daily de ce dossier.

Les chemins vers les vidéos et projets de référence sont relatifs au dossier de montage local.

## Autorisation ElevenLabs

Avant chaque génération ou régénération de voix avec ElevenLabs, soumettre le texte exact et demander l’accord explicite de l’utilisateur. Attendre sa confirmation pour cette prise. Une autorisation de connexion ou un accord donné pour une génération précédente ne suffit pas. Utiliser George pour les Shorts de MindShift Daily. Pour corriger un rythme trop lent, resserrer ou accélérer la prise existante au montage.

## Choix du format pour les Shorts

Choisir le format en fonction du sujet et de ce que le spectateur doit découvrir. Chercher une histoire dont l’enjeu se comprend dès l’ouverture, même si le spectateur découvre la personnalité. Faire ressortir ce que la scène apporte au public et le regard chrétien propre à MindShift Daily.

- **Anecdote.** Ouvrir sur un détail précis qui donne envie de comprendre la suite. Faire avancer la révélation avec la narration et les images, comme dans [les débuts de Dena Mwana à la chorale](https://www.youtube.com/shorts/Ahmc-79NdEM).
- **Rencontre.** Montrer le geste, l’échange ou les deux personnes dès que possible. Garder la réaction et le son direct lorsqu’ils font avancer la scène. **Jungeli et Moïse Mbiye — Tous les dimanches** est une référence pour ce format. Le souvenir de Jungeli conduit à la prière de Moïse, puis la narration revient au souvenir d’ouverture.
- **Parole directe.** Partir d’une question que le public peut se poser pour lui-même. Entrer sur les mots qui posent l’enjeu, puis garder la voix de l’orateur jusqu’à l’exemple et à la réponse. Adapter la durée et les coupes à la prise de parole. [Les deux références de montage](#références-pour-la-parole-directe)

1. **Choisir la scène avant d’écrire.** S’appuyer sur les résultats récents de la chaîne dans vidIQ et sur des références comparables au sujet. Repérer un détail, une décision, une réaction ou un geste filmé. Définir ce que la scène et le commentaire apportent au public chrétien de la chaîne. Proposer le sujet avant de produire et avancer sur un Short à la fois.
2. **Ouvrir au cœur du moment.** Dès la première image, montrer la personne en action ou le détail qui déclenche l’histoire. Choisir la parole originale ou la narration selon ce qui pose l’enjeu le plus clairement. Garder une accroche courte, un texte lisible et un mouvement de caméra lié au regard ou au geste.
3. **Faire avancer l’histoire par les images.** Viser 15 à 30 secondes pour un récit court. Privilégier les vraies vidéos des personnes et de l’événement. Dans une conversation, alterner la personne qui parle, celle qui écoute et le geste qui change la scène. Relancer l’attention par un changement de plan ou un recadrage selon le rythme du récit. Laisser durer un plan quand le geste ou la parole porte encore la scène. Garder les sous-titres pour les paroles importantes.
4. **Donner la priorité aux voix au bon moment.** Garder la voix originale pour le témoignage, la réaction ou la prière. Utiliser George pour le contexte, l’apport éditorial et le lien entre les extraits. Resserrer les pauses et caler les SFX sur des gestes, des coupes ou des transitions. Garder les ambiances utiles et couper les chansons, y compris celles des captations.
5. **Faire entendre et voir la boucle.** Livrer le moment promis, puis raccorder la dernière phrase à la première. Dans la référence, « Et chez sa tante, la louange, c’était… » revient sur Jungeli et « Tous les dimanches ». À l’image, la fin reprend les sept images source qui précèdent le plan d’ouverture, avec le même mouvement de caméra.
6. **Réutiliser les outils du montage jusqu’au contrôle.** Utiliser Video Shotcraft et Remotion pour les plans, les recadrages et la composition. Utiliser Lemo OpusCar pour les bruitages et le mix, et Reanimate pour repérer les images source et contrôler le raccord. Sur le rendu, lire la fin et le début d’un seul trait et vérifier l’accroche, l’intelligibilité des voix et la continuité de la boucle avant de livrer.

**Short de référence** · `MindShift Daily - Jungeli et Moïse Mbiye, tous les dimanches/Jungeli et Moïse Mbiye - Tous les dimanches.mp4` · **Extrait de la boucle** · `MindShift Daily - Jungeli et Moïse Mbiye, tous les dimanches/Boucle - fin et début.mp4` · **Plan de montage et repères audio** · `MindShift Daily - Jungeli et Moïse Mbiye, tous les dimanches/Projet Remotion/plans.json`

## Dépôts GitHub pour le montage visuel

1. **PySceneDetect au dérushage.** Sur une captation longue ou montée à plusieurs caméras, générer les vignettes et les repères de coupe. Regarder les plans repérés et choisir le geste, l’échange ou la réaction qui apporte quelque chose au récit. [Dépôt PySceneDetect](https://github.com/Breakthrough/PySceneDetect)
2. **MediaPipe pour préparer le recadrage vertical.** Choisir la personne à cadrer, relever ses repères de visage et lisser le déplacement dans Remotion. Si des repères manquent, interpoler sur les courtes interruptions ou reprendre le cadrage à la main. Vérifier sur le rendu que le visage et le geste important restent dans le cadre. [Dépôt MediaPipe](https://github.com/google-ai-edge/mediapipe)
3. **Onda pour souligner un détail utile.** Utiliser un accent ponctuel calé sur l’image ou sur la voix. Par exemple, `Underline` souligne « chaise » au moment où Déborah prononce le mot, sur le titre déjà présent. `Callout` peut pointer un détail filmé difficile à repérer. [Dépôt Onda](https://github.com/degueba/onda)
4. **Remotion Transitions pour raccorder deux plans.** Utiliser `Anchored Match Cut` quand un regard, une main ou un objet visible dans les deux plans peut guider l’œil à la coupe. Vérifier image par image avec Reanimate que le point d’ancrage reste au même endroit à la coupe et que le recadrage conserve le sujet. [Dépôt Remotion Transitions](https://github.com/GTKottman/remotion-transitions)

Pour tester une technique, comparer côte à côte le même passage avec la même piste audio et isoler le changement visuel. La démo de Déborah Lukalu montre les quatre usages sur une seule captation. **Voir la démo avant/après** · `outputs/MindShift Daily - Démo des dépôts vidéo/MindShift Daily - Démo avant-après.mp4`

## Monter un Short de parole directe

1. **Choisir un passage qui répond à une question vécue.** Avant de monter, formuler ce que le spectateur se demande au début, l’exemple qui éclaire cette question et ce qu’il peut retenir pour sa propre vie ou sa foi. Rendre l’enjeu clair dès l’ouverture par la parole, l’image ou un texte bref.
2. **Monter au rythme de l’orateur.** Garder sa voix originale, les étapes utiles de son raisonnement et les pauses qui donnent du poids à une question ou à une réponse. Resserrer les hésitations et les blancs superflus. Changer de plan ou de cadrage lorsqu’un regard, un geste ou une nouvelle idée le justifie. Garder les sous-titres sur les phrases clés.
3. **Donner à la réponse le temps d’arriver.** Laisser la durée suivre le passage choisi. Une prise de parole peut durer autour de deux minutes lorsqu’un exemple et sa conclusion portent l’écoute. Livrer la réponse complète avant le raccord de fin et vérifier que le retour à l’ouverture reste naturel.
4. **Comparer à âge égal.** Pour évaluer ce format, comparer les Shorts au même nombre de jours après publication, par exemple à J+7 ou J+30 selon les données disponibles. Regarder le taux de spectateurs qui continuent à regarder, la courbe de rétention et les sources de trafic. Les vues cumulées donnent l’ampleur de la diffusion.

### Références pour la parole directe

- **L’erreur qui bloque votre délivrance**, 2 min 07 s. Athom’s raconte un échange dans la prière. La question posée vers 0 min 12 s donne son fil au récit, qui débouche sur un conseil concret vers 1 min 44 s. [Voir le Short](https://www.youtube.com/shorts/fIJm_Tj52UE)
- **L’amour fraternel**, 1 min 48 s. L’orateur développe une affirmation à partir d’un exemple familier. Vers 0 min 47 s, il demande quelle faute pousserait une mère à renier son enfant. [Voir le Short](https://www.youtube.com/shorts/fvwXUXWLmUg)

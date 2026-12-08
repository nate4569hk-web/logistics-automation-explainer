# EP01 — AMR ou AGV : quelle différence réelle ? (script FR)

Statut : brouillon v1, 2026-12-08 · Dérivé du script maître ZH (`ep01-amr-vs-agv-script-zh.md`) · Durée cible 6–7 min
Ligne éditoriale : vulgarisation neutre, aucun argumentaire fournisseur ; les affirmations techniques renvoient aux manuels et aux normes.
⚠️ Les termes français signalés dans `docs/trilingual-glossary.md` sont à revérifier selon l'usage réel des clients avant publication.

---

## 0:00–0:30 Accroche
[Image : une allée d'entrepôt, une palette tombée. Le robot de gauche s'arrête et attend ; celui de droite la contourne.]
Voix off : Même entrepôt, même allée, une palette tombée. Un robot s'arrête et attend. L'autre la contourne. Ce n'est pas une question d'intelligence — ce sont deux philosophies de navigation complètement différentes. Dans cet épisode, on tranche la question AGV contre AMR, proprement.

## 0:30–1:15 Définitions
[Image : les deux véhicules côte à côte, noms complets à l'écran.]
Un AGV — véhicule à guidage automatique. Le mot-clé, c'est « guidage » : sa route est construite à l'avance, il ne fait que la suivre.
Un AMR — robot mobile autonome. Le mot-clé, c'est « autonome » : il perçoit son environnement, se localise et planifie lui-même son itinéraire.
En une phrase : l'AGV roule sur des rails invisibles ; l'AMR roule sur une carte.

## 1:15–2:30 La navigation — la différence centrale
[Image : bande magnétique, codes QR au sol, réflecteurs ; puis balayage lidar et carte construite en temps réel.]
Comment un AGV trouve-t-il son chemin ? L'infrastructure le lui dit. Bande magnétique au sol suivie par des capteurs sous le châssis. Grille de codes QR : chaque code indique au véhicule où il se trouve. Guidage laser par réflecteurs muraux, en triangulation. Dans tous les cas, l'humain construit d'abord la route ; le véhicule exécute.
Comment un AMR trouve-t-il son chemin ? Il perçoit. La technologie dominante est le SLAM laser : un lidar balaie les rayonnages, les poteaux et les murs, construit une carte en temps réel, localise le robot sur cette carte et planifie sa trajectoire. Le SLAM visuel fait la même chose avec des caméras. L'environnement lui-même sert de repère — aucune route à construire.

## 2:30–3:45 Quand l'environnement change
[Image : allée bloquée — l'AGV s'arrête et signale ; l'itinéraire de l'AMR se redessine sur la carte.]
C'est quand l'environnement change que l'écart se creuse.
Trajectoire bloquée : l'AGV s'arrête, attend, lève une alerte — il n'a pas de deuxième route. L'AMR évalue d'abord le blocage, replanifie un contournement si c'est possible, et n'escalade que s'il ne peut pas passer.
Changement d'implantation : pour un AGV, ce sont des travaux — arracher les bandes, reposer les codes, re-mesurer les réflecteurs, production arrêtée. Pour un AMR, c'est du logiciel — rescanner la carte ou modifier les stations, le plus souvent sans arrêter la production.
Nouveau point de prélèvement : prolonger l'infrastructure, contre ajouter un point sur la carte.
Attention : c'est la logique typique. Un AMR donné n'est pas automatiquement plus flexible qu'un AGV donné — la réalisation du fournisseur et le réglage sur site comptent.

## 3:45–4:45 Flexibilité et montée en charge
[Image : haute saison — un nouvel AMR rejoint la flotte ; l'écran de supervision montre des trajectoires entrelacées avec priorités.]
Ajouter des véhicules creuse encore l'écart. Un nouvel AMR rejoint la flotte en entrant sur le site, en se connectant au gestionnaire de flotte et en synchronisant la carte. Un nouvel AGV exige d'abord que ses « rails » existent.
Quand la flotte grandit, les deux mondes ont besoin d'une gestion de flotte — priorités de passage, gestion des intersections, planification des recharges. Aucun des deux n'y échappe.
L'écart de flexibilité tient donc surtout à ceci : les itinéraires et les stations se modifient-ils dans le logiciel, ou dans le sol ?

## 4:45–5:45 Le coût — pas seulement le prix du robot
[Image : schéma de répartition des coûts, sans chiffres : véhicule, infrastructure, arrêts d'installation, modifications d'implantation sur 5 ans.]
Ne comparez pas les prix catalogue.
Le coût caché de l'AGV, c'est l'infrastructure : bandes, codes QR, réflecteurs, main-d'œuvre d'installation, et les arrêts de production à chaque réimplantation. Le véhicule est souvent bon marché ; la « route » ne l'est pas.
Le coût caché de l'AMR, c'est le logiciel et les services : cartographie, logiciel de flotte, couverture Wi-Fi, mise en service et réglages. Sa route est virtuelle — et virtuel ne veut pas dire gratuit.
Faites le calcul sur cinq ans : prix du véhicule + infrastructure + coût de chaque modification × nombre de modifications. La fréquence à laquelle votre entrepôt change désigne le gagnant.

## 5:45–6:30 Sécurité et normes
[Image : champ de protection du lidar de sécurité, gros plan sur un arrêt d'urgence ; à l'écran : ISO 3691-4.]
« Mais un robot qui roule tout seul, est-ce sûr ? » Les deux familles appliquent la même logique de sécurité : un lidar de sécurité définit des champs de protection — dès qu'une personne ou un obstacle y entre, le véhicule ralentit ou s'arrête ; plus arrêts d'urgence et pare-chocs.
Et la même norme : ISO 3691-4, la norme de sécurité des chariots de manutention sans conducteur. Relisez le titre — « sans conducteur ». Aux yeux de la norme, AGV et AMR appartiennent à la même catégorie et sont certifiés selon les mêmes exigences de sécurité. Autonome ne veut dire ni sans supervision, ni sans norme.

## 6:30–7:15 Tableau de décision
[Image : le tableau de décision s'illumine ligne par ligne.]
Itinéraires fixes, cadence stable, boucles à fort volume inchangées pendant des années — l'AGV reste gagnant : éprouvé, simple, suffisant.
Implantations qui changent, trafic mixte avec des piétons, déploiements par phases — c'est là que le surcoût de l'AMR se justifie vraiment.
Et le cas qui progresse le plus : les flottes hybrides. Des AGV sur les liaisons fixes, des AMR dans les zones flexibles, chacun dans son domaine. Dans les projets réels, l'hybride est plus fréquent que les puristes.

## 7:15–7:45 Conclusion
[Image : retour dans l'allée du début ; la palette est dégagée, les deux robots passent.]
AMR contre AGV, ce n'est donc ni nouveau contre ancien, ni intelligent contre bête. C'est trajectoire fixe contre navigation libre.
Plus votre entrepôt change souvent, plus la navigation libre vaut son prix. Moins il change, plus la trajectoire fixe est rentable.
Prochain épisode : les « yeux » de l'AMR — comment le SLAM laser trouve réellement son chemin.

---

## Vérifications avant enregistrement (check-list AGENTS.md)
- [x] Aucun chiffre de taille ou de part de marché dans ce script
- [x] Norme citée par son numéro exact et son champ d'application (ISO 3691-4, chariots sans conducteur)
- [ ] Formulations navigation/sécurité revérifiées sur les manuels fournisseurs actuels (auteur, avant enregistrement)
- [ ] Termes FR ⚠️ revérifiés selon l'usage réel des clients (avant publication)

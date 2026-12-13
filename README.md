<p align="left">
  <img src="./assets/logo.png" alt="Learnity" height="42" />
</p>

# Learnity PDF Course Design (`learnity-pdf-course-design`)

Skill officiel de conception éditoriale et pédagogique pour la plateforme **Learnity**. Il permet à un assistant IA compatible avec le format `SKILL.md` de créer automatiquement des **cours PDF détaillés**, des **cahiers d'exercices & chasses aux bugs**, des **antisèches recto-verso imprimables** et des **conducteurs de tournage vidéo** fidèles à la charte graphique et à la pédagogie Learnity.

---

## Pourquoi ce skill ?

Les supports de cours classiques vieillissent vite et poussent souvent les élèves soit à lire passivement, soit à copier-coller des réponses d'IA sans comprendre. Ce skill impose deux standards systématiques :

1. **Une identité visuelle cohérente et imprimable** (palette Papier/Encre/Orange Déclic/Surligneur, typographie lisible `>= 10pt`, zéro emoji, schémas vectoriels SVG).
2. **Une pédagogie active adaptée à la génération IA** : micro-modules orientés projet, schémas en **mode vision neuronale**, défis courts sans IA, chasses aux bugs, duels *Pratique fragile vs Pratique propre*, réflexes *Pilote IA* et questions Feynman (*Explique avec tes mots*).
3. **Une veille d'évolution obligatoire** : avant de structurer un nouveau cours, l'assistant demande ou vérifie s'il existe des évolutions récentes (outils, standards, méthodes) afin d'éviter d'enseigner des pratiques obsolètes.

---

## Structure du dépôt

```text
learnity-pdf-course-design/
├── SKILL.md          # Instructions et déclencheurs du skill (format standard)
├── assets/
│   └── logo.png      # Logo officiel Learnity embarqué pour les couvertures PDF
├── README.md         # Documentation complète et guide d'utilisation
├── ROADMAP.md        # Feuille de route et futures évolutions prévues
├── CHANGELOG.md      # Historique des versions
└── LICENSE           # Licence d'utilisation
```

---

## Installation & Partage

### Option 1 : Importer dans Gemini / gestionnaire de Skills
1. Téléchargez le dépôt en `.zip` (ou clonez-le) :
   ```bash
   git clone https://github.com/Ibrahima96/skill-learnity-design-pdf-cours.git
   ```
2. Dans l'interface de gestion des Skills, importez le dossier `learnity-pdf-course-design/` (contenant `SKILL.md` et `assets/logo.png`).
3. Vérifiez que le skill est bien activé.

### Option 2 : Publier sur votre propre dépôt GitHub
```bash
cd skill-learnity-design-pdf-cours
git init
git add .
git commit -m "feat: initial release of learnity-pdf-course-design skill (v1.0.0)"
git branch -M main
git remote add origin https://github.com/Ibrahima96/skill-learnity-design-pdf-cours.git
git push -u origin main
```

---

## Comment l'utiliser (Exemples de prompts)

Le skill se déclenche automatiquement dès que vous mentionnez **`Learnity`**, **`style Learnity`** ou **`cours Learnity`**.

### 1. Créer un cours PDF complet sur un nouveau sujet
> « Crée un cours PDF complet sur **JavaScript moderne** en **style Learnity**, avec schémas en mode vision neuronale, exemples commentés et projet fil rouge. Vérifie d'abord les dernières évolutions à intégrer. »

### 2. Remodeler un ancien support de cours PDF
> « Voici notre ancien PDF de cours [joindre le fichier]. Remodèle-le en **cours Learnity** : remplace toutes les notions obsolètes, ajoute des schémas vision neuronale, des réflexes Pilote IA et des quiz corrigés. »

### 3. Générer le pack pratique compagnon
> « Crée le **cahier d'exercices et chasse aux bugs** ainsi que **l'antisèche recto-verso** en **style Learnity** pour accompagner ce cours. »

### 4. Préparer les scripts vidéo de tournage
> « Génère le **conducteur de tournage PDF en style Learnity** avec des scripts courts de 2 à 3 minutes pour chaque module + 3 vidéos bonus. »

---

## Charte graphique intégrée

| Rôle | Nom | Code Hex | Proportion cible |
| :--- | :--- | :--- | :--- |
| Fond de page | **Papier** | `#FAF8F3` | 60 % |
| Texte, titres, blocs sombres | **Encre** | `#15130F` | 25 % |
| Accents, badges, progression | **Orange Déclic** | `#FF5B1F` | 10 % |
| Mots-clés à retenir | **Surligneur** | `#FFE36E` | 5 % |
| Liens & code inline | **Orange texte** | `#C2410C` | Fonctionnel |
| Badges & bandeaux | **Orange doux** | `#FFE8DC` | Fonctionnel |
| Texte secondaire & footers | **Encre atténuée** | `#6B655B` | Fonctionnel |
| Bordures & séparateurs | **Filet** | `#E4DFD4` | Fonctionnel |
| Bonne réponse / Code propre | **Succès** | `#15803D` | Fonctionnel |
| Erreur / Chasse aux bugs | **Erreur** | `#B91C1C` | Fonctionnel |
| Attention / Feynman | **Alerte** | `#B45309` | Fonctionnel |

---

## Piliers pédagogiques Learnity

Chaque cours généré avec ce skill s'appuie sur 6 mécanismes d'ancrage :

- **Mode Vision Neuronale** : schémas vectoriels SVG sur fond Encre (`#15130F`) reliant visuellement les concepts clés.
- **Défis Express sans IA (5 à 10 min)** : micro-exercices autonomes pour bâtir les réflexes de base.
- **Chasse aux Bugs** : extraits volontairement cassés à diagnostiquer (avec DevTools / lecture critique).
- **Duels Pratique Fragile vs Pratique Propre** : comparaisons côte à côte pour développer l'œil critique face au code généré par IA.
- **Réflexes Pilote IA** : apprendre à demander des indices et explications plutôt que des solutions toutes faites.
- **Méthode Feynman (*Explique avec tes mots*)** : questions ouvertes sans jargon + quiz de validation avec corrigés détaillés.

---

## Contribuer & Faire évoluer le Skill

Consultez [`ROADMAP.md`](./ROADMAP.md) pour la liste des prochaines évolutions prévues. Pour proposer une amélioration :

1. Créez une branche (`git checkout -b feat/nouvelle-amelioration`).
2. Modifiez `SKILL.md` en respectant la limite de concision (< 500 lignes, style impératif, pas d'emojis).
3. Documentez votre changement dans `CHANGELOG.md` et ouvrez une Pull Request.

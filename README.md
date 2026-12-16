# 🎓 Tuteur IA — le template

<p align="center">
  <img src="public/Geppetto.jpg" alt="Geppetto, le tuteur livré en démonstration" width="280">
</p>

**Crée ton propre tuteur pédagogique interactif** : un chatbot qui enseigne *ton* sujet, à *ton* public, avec *tes* schémas, hébergé en ligne à ton adresse.

Tu n'écris pas de code. Tu remplaces six fichiers de contenu.

👀 **Voir ce que ça donne** : [geppetto-mecanique-des-skills.netlify.app](https://geppetto-mecanique-des-skills.netlify.app/) — un tuteur qui explique le fonctionnement des Skills de Claude. C'est le cours de démonstration livré avec ce template : tu le remplaceras par le tien.

---

## Ce que le template sait faire

| | |
|---|---|
| 🎚️ **S'adapter au niveau** | L'apprenant annonce où il en est, le tuteur ajuste ses explications |
| 🖼️ **Illustrer** | Les schémas s'affichent au bon moment, agrandissables dans un volet latéral |
| 📚 **Suivre un programme** | Le cours avance module par module, avec des pauses de vérification |
| 🛡️ **Tenir son périmètre** | Il refuse les hors-sujet et résiste aux tentatives de manipulation |
| 🖨️ **S'imprimer** | La conversation entière s'exporte en PDF |
| 💸 **Coûter zéro** | Gemini, Netlify et GitHub suffisent en offre gratuite |

---

## 🎓 Comment démarrer : le tutoriel interactif guidé

L'intégralité de la création de ton tuteur est pilotée par un tutoriel interactif intégré : **[`TUTORIAL.md`](TUTORIAL.md)**.

### Le principe
Tu ne touches à aucune ligne de code. Ton assistant IA joue le rôle de formateur personnel et déroule les 9 étapes avec toi :
- 🛠️ **Boîte à outils** : vérification et installation assistée des outils nécessaires
- 📝 **Contenu sur-mesure** : découpage de ton propre cours (à partir de tes notes, PDF ou slides)
- 🎨 **Identité du tuteur** : personnalisation du nom, du ton et de l'avatar
- 🚀 **Mise en ligne** : déploiement gratuit sur Netlify

### Pour lancer l'aventure :
1. Duplique ce dépôt via le bouton vert **« Use this template »** (en haut de cette page) → *Create a new repository*.
2. Ouvre ton nouveau dépôt dans ton éditeur IA favori (Antigravity, Cursor, Claude Code, Windsurf...).
3. Écris simplement à ton assistant :

> 💬 *« Lis le fichier TUTORIAL.md et guide-moi pas à pas pour créer mon tuteur IA. »*

---

## Adapter le tuteur à ton sujet

Tout se joue dans **`src/content/`**. Six fichiers, aucun code.

| Fichier | Ce que tu y mets |
|---|---|
| `programme.md` | **Ton cours**, module par module. C'est l'essentiel du travail. |
| `tuteur.json` | Nom du tuteur, avatar, contact, boutons de réponse rapide |
| `prompt-systeme.md` | Sa personnalité, son ton, son périmètre |
| `accueil.md` | Le premier message que voit l'apprenant |
| `ressources.md` | Les liens et documents qu'il peut recommander |
| `illustrations.md` | Quelle image afficher, et à quel moment |

Le dossier **[`examples/tuteur-vierge/`](examples/tuteur-vierge/)** contient ces six fichiers **vides et commentés**, avec une trame de module réutilisable. Copie-les par-dessus `src/content/` et remplis les cases — son README explique l'ordre conseillé.

**Tes images** vont dans `public/assets/`, et tu les déclares dans `illustrations.md`. Le format SVG est recommandé : quelques kilo-octets, net à tout zoom, et une IA sait en générer.

> ⚠️ Les fichiers de `src/content/` sont lus au démarrage du serveur. Après une modification, **relance `npm run dev`**.

---

## Mettre en ligne

1. **Pousse** ton dépôt sur GitHub
2. Sur [Netlify](https://www.netlify.com/) : *Add new site* → *Import an existing project* → choisis ton dépôt
3. Déploie

**Aucune variable d'environnement à configurer.** Chaque visiteur saisit sa propre clé Gemini dans l'interface du tuteur : ton quota reste intact, et tu n'as aucun secret à gérer.

Le fichier `netlify.toml` contient déjà la configuration : commande de build, dossier publié, et l'inclusion de `src/content/` dans le bundle de la fonction serveur.

Ensuite, chaque `git push` redéploie automatiquement.

---

## Structure du dépôt

```
src/content/          ← tes six fichiers de contenu
public/               ← ce que le visiteur voit (avatar, schémas)
  assets/             ← les illustrations du cours
examples/
  tuteur-vierge/      ← les gabarits à copier pour ton propre sujet
  cours-test/         ← le cours de test prêt à l'emploi (Geppetto / mayonnaise)
src/App.tsx           ← l'interface
server.ts             ← serveur de développement local
netlify/functions/    ← la fonction serveur en production
_ressources-cours/    ← dépose ici ta matière première (PDF, notes…)
AGENTS.md             ← consignes pour les assistants IA (architecture, pièges, règles)
CLAUDE.md             ← pointe vers AGENTS.md
```

> 🤖 **Tu travailles avec un assistant IA ?** [`AGENTS.md`](AGENTS.md) lui donne tout ce qu'il faut savoir : l'architecture, la frontière entre contenu et moteur, les pièges connus et les règles de conduite. Codex le lit automatiquement, Claude Code y accède via [`CLAUDE.md`](CLAUDE.md), et pour Antigravity la procédure est décrite à l'Étape 3 du tutoriel.

Les autres documents : [`ROADMAP.md`](ROADMAP.md) (évolutions envisagées), [`ABONNEMENTS_ET_LIMITES.md`](ABONNEMENTS_ET_LIMITES.md) (quotas et coûts), [`RESET-ENVIRONNEMENT.md`](RESET-ENVIRONNEMENT.md) (repartir de zéro).

---

## Sous le capot

| Couche | Technologies |
|---|---|
| **Interface** | React 19 · Vite 6 · TailwindCSS 4 |
| **Serveur local** | Express (`server.ts`, lancé via `tsx`) |
| **Serveur en production** | Netlify Functions (`netlify/functions/chat.ts`) |
| **IA** | Google Gemini, modèle et température réglables dans `ai-config.json` |
| **Hébergement** | Netlify |

---

## ⚖️ Licence

Double licence :

- **Open source / non commercial** → [GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)
- **Usage commercial** → licence commerciale requise

📩 Demandes d'usage commercial : lecinquiemejour@gmail.com

## ✍️ Auteur

**Jean-Noël Lefebvre** — [LinkedIn](https://www.linkedin.com/company/le-5-%C3%A8me-jour/) · [GitHub](https://github.com/lecinquiemejour-code) · lecinquiemejour@gmail.com

## À propos de l'auteur

<!-- Tableau HTML : GitHub ignore le CSS dans les README, le tableau est le seul moyen de placer la photo à côté du texte. -->
<table>
  <tr>
    <td width="170" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/lecinquiemejour-code/lecinquiemejour-code/main/assets/jean-noel-lefebvre-rond.png" width="130" alt="Portrait de Jean-Noël Lefebvre"><br>
      <sub>Lyon · France</sub>
    </td>
    <td valign="top">
      <h3><a href="https://cv-jean-noel.netlify.app/">Jean-Noël Lefebvre</a></h3>
      <p><strong>Développeur &amp; formateur en IA générative</strong></p>
      <p>De l'électronique embarquée aux agents IA, mon fil conducteur reste le même : comprendre un besoin, concevoir un outil utile et rendre la technologie accessible.</p>
      <p>Mon parcours associe plus de 35 ans de R&amp;D, d'innovation et de transmission. Aujourd'hui, j'exerce en freelance sous le nom <strong>Le Cinquième Jour</strong>, avec deux activités : je développe des solutions agentiques (agents, RAG…), et je forme à l'IA générative et au développement assisté par IA.</p>
      <p><code>Électronique &amp; logiciel embarqué</code> <code>Agents IA &amp; RAG</code> <code>Formation &amp; pédagogie</code></p>
      <p><a href="https://cv-jean-noel.netlify.app/"><strong>Découvrir mon CV interactif</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/jnlootsidebox/">Me retrouver sur LinkedIn</a></p>
    </td>
  </tr>
</table>

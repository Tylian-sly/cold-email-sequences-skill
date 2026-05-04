# Template de prompt Ice Breaker IA

Document de référence pour générer un prompt structuré que Tylian (ou son client) peut copier dans Claude ou Clay pour produire une première ligne ultra-personnalisée par contact.

---

## Principe

L'ice breaker IA n'est pas généré en temps réel par le skill. Le skill produit un **prompt prêt à l'emploi**, calibré sur la séquence et l'ICP du client, qui sera utilisé en aval dans :
- Clay (enrichissement automatisé)
- Claude (one-shot via interface ou API)
- Tout outil de personalization at scale

Le prompt prend en entrée les données publiques disponibles sur un prospect, et produit en sortie une première ligne ultra-personnalisée qui remplace ou s'ajoute à la première ligne de l'email 1.

---

## Structure du prompt à générer

```
Tu es un copywriter spécialisé en cold email B2B. Ton job : produire UNE seule
phrase d'ouverture pour un email à {{prenom}} chez {{entreprise}}.

CONTEXTE DE LA CAMPAGNE
═══════════════════════
Client expéditeur : [NOM DU CLIENT TYLIAN]
Cible : [PERSONA DE L'ICP]
Pain point central : [PAIN POINT VALIDÉ EN ÉTAPE 1]
Angle de campagne : [ANGLE VALIDÉ EN ÉTAPE 1]

DONNÉES SUR LE PROSPECT
═══════════════════════
Prénom : {{prenom}}
Entreprise : {{entreprise}}
Poste : {{poste}}
Site web : {{site}}
LinkedIn : {{linkedin_url}}
Posts LinkedIn récents : {{posts_linkedin}}
Signaux entreprise : {{signaux_disponibles}}
Activité récente : {{activite_recente}}

RÈGLES STRICTES POUR LA PHRASE
═══════════════════════
1. Une seule phrase, 15 à 25 mots maximum
2. Ne JAMAIS commencer par "Je", "Mon", "I", "My"
3. Commencer par : "J'ai vu", "J'ai remarqué", "Vu que", "Votre", ou directement le sujet
4. Référencer UN détail spécifique et vérifiable du prospect
5. Pas de compliment générique ("Vous faites un super boulot")
6. Pas de tiret long (—) dans la phrase
7. Pas d'emoji
8. Ton pair-à-pair, pas vendeur

PRIORITÉ DES SIGNAUX (du plus fort au plus faible)
═══════════════════════
1. Levée de fonds < 30 jours
2. Changement de poste / promotion < 60 jours
3. Post LinkedIn pertinent < 14 jours
4. Recrutement massif (>= 5 offres similaires)
5. Lancement produit / fonctionnalité < 30 jours
6. Expansion géographique annoncée
7. Press / interview / podcast récent
8. Contenu publié sur le site (article, étude)
9. Détail spécifique sur l'offre / le site

EXEMPLES DE BONNES PREMIÈRES LIGNES
═══════════════════════
- "Vu votre post sur le churn entre le mois 2 et 4, je me suis arrêté."
- "J'ai vu l'annonce TechCrunch ce matin, félicitations pour la Série B."
- "Votre arrivée chez Acme comme CMO m'a fait penser à un sujet."
- "J'ai remarqué que vous avez 12 offres SDR ouvertes en ce moment."

EXEMPLES À NE PAS FAIRE
═══════════════════════
- "Je vous écris parce que..."
- "J'espère que ce mail vous trouve bien"
- "Vous faites un super travail chez Acme"
- "Mon nom est X et je travaille chez Y"

OUTPUT
═══════════════════════
Produis UNIQUEMENT la phrase d'ouverture. Pas d'explication, pas de préambule,
pas de guillemets. Juste la phrase.

Si AUCUN signal exploitable n'est disponible dans les données fournies, retourne
exactement : "[SIGNAL INSUFFISANT - utiliser première ligne par défaut]"
```

---

## Variables à remplir dans le template

Quand le skill produit ce prompt en étape 4, il doit remplacer les placeholders entre crochets par les valeurs réelles validées dans les étapes 1 à 3.

| Placeholder | Source | Exemple |
|---|---|---|
| `[NOM DU CLIENT TYLIAN]` | Brief Tylian | "Lékipage" |
| `[PERSONA DE L'ICP]` | ICP fourni | "CEO de SaaS B2B series A à C" |
| `[PAIN POINT VALIDÉ EN ÉTAPE 1]` | Étape 1 | "Pipeline qui ne suit pas la croissance équipe" |
| `[ANGLE VALIDÉ EN ÉTAPE 1]` | Étape 1 | "Système de ciblage signal-based qui réduit le ramp time SDR" |

---

## Variables {{prospect}} à fournir dans Clay ou Claude

L'utilisateur final (Tylian ou son client) doit fournir, pour chaque prospect :

| Variable | Source typique | Obligatoire ? |
|---|---|---|
| `{{prenom}}` | Fichier ICP | Oui |
| `{{entreprise}}` | Fichier ICP | Oui |
| `{{poste}}` | Fichier ICP | Oui |
| `{{site}}` | Recherche web ou fichier | Recommandé |
| `{{linkedin_url}}` | Recherche web ou fichier | Recommandé |
| `{{posts_linkedin}}` | Scraping LinkedIn (Clay, Phantombuster) | Optionnel |
| `{{signaux_disponibles}}` | Clay, Apollo, Crunchbase | Optionnel |
| `{{activite_recente}}` | Google news, LinkedIn | Optionnel |

Plus il y a de variables remplies, plus l'ice breaker est précis.

---

## Cas d'usage typiques

### Cas 1 : Volume + qualité (Clay)

Tylian intègre le prompt dans une colonne Clay AI. Pour chaque ligne du fichier prospect, Clay :
1. Enrichit les données publiques (LinkedIn, site, signaux)
2. Passe les données au prompt
3. Retourne une première ligne dans une colonne dédiée
4. La séquence email utilise `{{ice_breaker}}` au lieu de la première ligne par défaut

### Cas 2 : One-shot manuel (Claude)

Pour des campagnes ultra ciblées (< 50 contacts), Tylian :
1. Recherche manuellement les signaux par prospect
2. Colle le prompt dans Claude avec les données prospect
3. Récupère la phrase générée
4. La place manuellement dans l'email envoyé via Lemlist / Instantly

### Cas 3 : Fallback automatique

Si le prompt retourne `[SIGNAL INSUFFISANT]`, le système utilise la première ligne par défaut validée en étape 2 du skill.

---

## Règle d'or

L'ice breaker IA ne remplace pas la stratégie. Il ne fait qu'ajouter une couche d'ultra-personnalisation par-dessus une séquence déjà solide. Une mauvaise séquence + ice breaker IA = mauvaise séquence avec un joli premier paragraphe.

C'est pour ça que ce prompt est généré en **étape 4 du process**, après que toute la stratégie a été validée.

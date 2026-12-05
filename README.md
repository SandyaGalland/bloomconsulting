# Bloom Consulting — site web

Site vitrine trilingue (français / anglais / espagnol) de Bloom Consulting, en HTML et CSS simples.
Pas de WordPress, pas de base de données, pas d’extensions à mettre à jour : un seul fichier, `index.html`, hébergé gratuitement par GitHub Pages.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Tout le site : textes FR + EN + ES, mise en page, boutons de langue |
| `images/` | Logos des références (à déposer, voir `images/LISEZ-MOI.txt`) |

## Mettre le site en ligne (une seule fois)

1. Sur GitHub, ouvrir le dépôt → **Settings** → **Pages** (menu de gauche).
2. Sous « Build and deployment » : **Source = Deploy from a branch**, **Branch = `main`**, dossier **`/ (root)`** → **Save**.
3. Après une ou deux minutes, le site est visible à l’adresse :
   **https://sandyagalland.github.io/bloomconsulting/**

## Modifier un texte

1. Sur GitHub, ouvrir `index.html` et cliquer sur le crayon ✏️ (« Edit this file »).
2. Chercher le texte avec Ctrl+F. Chaque texte existe en trois versions côte à côte :
   ```html
   <p data-lang="fr">Texte en français…</p>
   <p data-lang="en">English text…</p>
   <p data-lang="es">Texto en español…</p>
   ```
   Modifier les trois pour garder les langues cohérentes.
3. Cliquer sur **Commit changes**. Le site est mis à jour en une à deux minutes.

## Ajouter les logos des références

Télécharger les 4 logos depuis la médiathèque WordPress, puis sur GitHub : dossier `images/` → **Add file** → **Upload files**.
Noms attendus : `pnp.png`, `ge.jpg`, `cap-biz.png`, `logo-miod.png`. Un logo absent est simplement masqué.

## Lien direct vers une langue

- Français : `…/bloomconsulting/?lang=fr`
- Anglais : `…/bloomconsulting/?lang=en`
- Espagnol : `…/bloomconsulting/?lang=es`

Sans paramètre, le site s’affiche dans la langue du navigateur du visiteur, puis retient son choix.

## Garder l’adresse bloomconsultingpro.com (plus tard)

Quand le nouveau site est validé :

1. GitHub → **Settings** → **Pages** → **Custom domain** : saisir `bloomconsultingpro.com` → **Save**, puis cocher **Enforce HTTPS** dès que possible.
2. Chez le fournisseur du nom de domaine (là où il a été acheté), remplacer les enregistrements DNS du domaine par :
   - 4 enregistrements **A** pour `@` : `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 enregistrement **CNAME** pour `www` → `sandyagalland.github.io`
3. La bascule prend de quelques minutes à quelques heures. L’hébergement WordPress peut ensuite être résilié — **mais pas le nom de domaine**, qui doit rester renouvelé.

Documentation officielle : https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site

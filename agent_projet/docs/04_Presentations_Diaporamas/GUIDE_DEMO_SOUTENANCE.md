# Guide de Demonstration ShopLoc (Soutenance M2 MIAGE GLOP)

Ce guide decrit pas a pas comment demarrer la plateforme complete en local, executer le scenario de demonstration de bout en bout (client multi-boutiques, rollback 2PC, retrait progressif par boutique) et remettre la base dans son etat initial.

---

## 1. Demarrage complet de la plateforme

### 1.1. Prerequis
- Docker Desktop lance et actif
- Node.js / npm (pour le serveur de developpement front-end Vite)
- Python 3 (pour le script d'initialisation `demo/seed_demo.py`)
- Les 6 depots clones au meme niveau sous un dossier parent commun (`microservices/`) :
  - `shoploc-platform`
  - `shoploc-auth-service`
  - `shoploc-merchant-catalog-service`
  - `shoploc-cart-order-service`
  - `shoploc-loyalty-service`
  - `shoploc-frontend`

> **Attention aux ports deja occupes sur le poste :**
> - Port `5432` : assurez-vous qu'aucun autre serveur PostgreSQL local ne tourne deja sur le port `5432`.
> - Port `3000` : si une autre application locale occupe le port `3000`, definissez `FRONTEND_PORT=3001` avant de lancer Docker Compose (l'interface de demonstration utilise Vite sur le port `5173`).

### 1.2. Lancer les services back-end (Docker Compose)

Depuis le dossier racine contenant `microservices/` :

**Sous Windows PowerShell :**
```powershell
$env:FRONTEND_PORT="3001"
docker compose -f microservices\shoploc-platform\docker-compose.yml up -d --build
```

**Sous Linux / macOS (Bash) :**
```bash
FRONTEND_PORT=3001 docker compose -f microservices/shoploc-platform/docker-compose.yml up -d --build
```

Verifier que les conteneurs sont actifs :
```powershell
docker compose -f microservices\shoploc-platform\docker-compose.yml ps
```

Services attendus :
- `shoploc-postgres` (port `5432`, Healthy)
- `shoploc-auth-service` (port `8081`)
- `shoploc-merchant-catalog-service` (port `8082`)
- `shoploc-cart-order-service` (port `8083`)
- `shoploc-loyalty-service` (port `8084`)
- `shoploc-bank-mock` (port `8085`, Healthy)

### 1.3. Initialiser le jeu de donnees de demonstration

Attendez une vingtaine de secondes que les services Spring Boot soient prets, puis executez le script idempotent `seed_demo.py` :

**Sous Windows PowerShell (avec l'environnement virtuel du projet ou Python 3) :**
```powershell
python microservices\shoploc-platform\demo\seed_demo.py
```

**Sous Linux / macOS :**
```bash
python3 microservices/shoploc-platform/demo/seed_demo.py
```

Le script cree automatiquement (s'ils sont absents) :
- Les 3 comptes utilisateurs (`julie.lemaire@shoploc.test`, `suzanne.fournil@shoploc.test`, `marc.epicerie@shoploc.test`)
- Les 5 categories de produits
- Les 2 boutiques actives liees exclusivement a leurs gerants respectifs (`Le Fournil de Suzanne` -> id `1`, `Epicerie Fine du Centre` -> id `2`)
- Les 6 produits initiaux avec leurs stocks de depart (`45`, `30`, `4`, `0`, `18`, `25`)

### 1.4. Lancer l'interface front-end (Vite)

Dans un terminal dedie :
```powershell
npm --prefix microservices\shoploc-frontend install
npm --prefix microservices\shoploc-frontend run dev -- --host 127.0.0.1
```

L'application est desormais accessible a l'adresse : **http://127.0.0.1:5173/**

---

## 2. Comptes et donnees de reference pour la demo

| Role | Email | Mot de passe | Perimetre visible |
| :--- | :--- | :--- | :--- |
| Cliente (Citoyenne) | `julie.lemaire@shoploc.test` | `ShopLocDemo2026!` | Vitrine multi-boutiques, panier, page `Mon profil` |
| Commercante 1 | `suzanne.fournil@shoploc.test` | `ShopLocDemo2026!` | Exclusivement *Le Fournil de Suzanne* (Stocks & Retraits) |
| Commercant 2 | `marc.epicerie@shoploc.test` | `ShopLocDemo2026!` | Exclusivement *Epicerie Fine du Centre* (Stocks & Retraits) |

**Catalogue initial :**
- **Le Fournil de Suzanne (Boutique 1)** :
  - *Baguette Tradition Label Rouge* — `1.20 EUR` (stock `45`)
  - *Croissant Pur Beurre AOP* — `1.10 EUR` (stock `30`)
  - *Pain au Chocolat Feuillete* — `1.25 EUR` (stock `4`, badge *"Plus que 4"*)
  - *Tartelette Citron Meringuee* — `3.50 EUR` (stock `0`, badge *"Epuise"*)
- **Epicerie Fine du Centre (Boutique 2)** :
  - *Confiture de Fraises des Hauts-de-France* — `4.80 EUR` (stock `18`)
  - *Jus de Pommes Artisanal 1L* — `3.20 EUR` (stock `25`)

---

## 3. Preparation du navigateur avant de passer devant le jury

La session authentifiee etant isolee par onglet (`sessionStorage`), preparez **3 onglets separes** dans votre navigateur sur `http://127.0.0.1:5173/` :

1. **Onglet 1 (Parcours Client)** : laissez-le en visiteur sur la page d'accueil publique au debut de la presentation.
2. **Onglet 2 (Le Fournil de Suzanne)** : cliquez sur `Connexion / Inscription`, connectez `suzanne.fournil@shoploc.test` / `ShopLocDemo2026!`, et positionnez l'onglet sur `Stocks` ou `Retraits`.
3. **Onglet 3 (Epicerie Fine du Centre)** : cliquez sur `Connexion / Inscription`, connectez `marc.epicerie@shoploc.test` / `ShopLocDemo2026!`.

---

## 4. Deroule detaille de la demonstration (Etape par Etape)

### Etape 1 — Accueil public, navigation visiteur et panier multi-boutiques (Onglet 1)

**Ce qu'il faut faire :**
1. Montrer la page d'accueil publique sur `http://127.0.0.1:5173/`.
2. Utiliser la barre de recherche ou les filtres (ex. `Par commerce`, `Disponible uniquement`).
3. Ajouter **1 Baguette Tradition** (Boutique 1) et **1 Confiture de Fraises** (Boutique 2) dans le panier.
4. Ouvrir le tiroir `Panier` en haut a droite : montrer que les articles sont automatiquement regroupes par boutique, avec le bouton **`Se connecter pour commander`**.

**Ce qu'il faut dire :**
> "Voici l'interface citoyenne ShopLoc. Un visiteur arrive naturellement sur la vitrine locale des commerces de Lille sans etre bloque sur un ecran de connexion. Le catalogue est alimente en temps reel par le microservice `merchant-catalog-service`. Le citoyen peut composer un panier unique melangeant plusieurs boutiques de quartier — ici une boulangerie et une epicerie — avant meme de s'authentifier."

---

### Etape 2 — Connexion reelle du citoyen et conservation du panier (Onglet 1)

**Ce qu'il faut faire :**
1. Dans le panier, cliquer sur **`Se connecter pour commander`** (ou dans la barre de navigation sur **`Connexion / Inscription`**).
2. Saisir `julie.lemaire@shoploc.test` et `ShopLocDemo2026!`, puis cliquer sur **`Se connecter`**.
3. Montrer le retour immediat sur l'accueil client : le bouton `Connexion / Inscription` a disparu et laisse place a **`Mon profil`** et **`Deconnexion`**, tandis que le badge **`Panier`** a bien conserve les 2 articles.

**Ce qu'il faut dire :**
> "Au moment de commander, Julie s'authentifie aupres du microservice `auth-service` qui lui delivre un jeton JWT signe. La navigation s'adapte strictement a son role citoyen (aucun acces aux interfaces commercants) et son panier en cours est conserve sans perte."

---

### Etape 3 — Demonstration de resilience transactionnelle 2PC : Refus bancaire HTTP 402 (Onglet 1 -> Onglet 2)

**Ce qu'il faut faire :**
1. Ouvrir le tiroir **`Panier`**.
2. Cocher la case **`Simuler un refus bancaire (demo)`**.
3. Cliquer sur **`Confirmer et payer`**.
4. Observer le bandeau d'erreur explicite : *"Paiement refuse par votre banque. Aucun montant n'a ete debite et vos articles ont ete remis en rayon."*
5. Montrer rapidement l'onglet 2 (Suzanne -> `Stocks`) pour prouver que le stock de Baguette est toujours a `45` (et Confiture a `18`).

**Ce qu'il faut dire :**
> "Le checkout repose sur un coordinateur Two-Phase Commit dans `cart-order-service`. Lors du clic sur payer, le service bloque d'abord temporairement les stocks dans `catalog-service`, puis interroge notre simulateur bancaire `bank-mock`. Comme la banque repond ici par un refus HTTP 402, le coordinateur declenche automatiquement la phase d'annulation (Rollback) : la commande est liberee et les stocks sont restitues a l'identique sans aucun etat incoherent."

---

### Etape 4 — Commande nominale reussie et suivi sur Mon Profil (Onglet 1)

**Ce qu'il faut faire :**
1. Dans le **`Panier`** de Julie, **decocher** `Simuler un refus bancaire (demo)`.
2. Cliquer sur **`Confirmer et payer`**.
3. Une modale de confirmation apparait avec une reference lisible **`CMD-XXXX`** et un code de retrait **`RET-XXXX`** (exemple : `CMD-9A2B` et `RET-9A2B`). Noter ce code `RET-XXXX`, puis fermer la modale.
4. Cliquer sur **`Mon profil`** dans la barre de navigation.
5. Montrer les deux sections de la page :
   - Les informations personnelles du compte (`Julie Lemaire`, `julie.lemaire@shoploc.test`, `Citoyen`, `Lille`).
   - L'onglet **`En cours de retrait`** : la commande y figure avec le badge `Prête pour retrait`, son code `RET-XXXX` et son decoupage boutique par boutique (*Le Fournil de Suzanne* : `À retirer` ; *Epicerie Fine du Centre* : `À retirer`).

**Ce qu'il faut dire :**
> "En mode nominal, la banque autorise le debit (HTTP 200), les reservations sont confirmees et la commande passe a l'etat `CONFIRMED`. Dans son espace `Mon profil`, Julie retrouve ses informations et le suivi detaille de sa commande decoupee boutique par boutique, avec son code de retrait unique `RET-XXXX` a presenter au comptoir."

---

### Etape 5 — Cloisonnement des commercants et retrait partiel 1/2 (Onglet 2 -> Onglet 1)

**Ce qu'il faut faire :**
1. Basculer sur l'**Onglet 2 (Suzanne — Le Fournil de Suzanne)**.
2. Montrer d'abord l'onglet **`Stocks`** : Suzanne ne voit que ses 4 produits de boulangerie (et le stock de la Baguette a bien baisse a `44`).
3. Cliquer sur **`Retraits`** : montrer que Suzanne voit la commande **`CMD-XXXX`** avec **uniquement la Baguette** (total `1.20 EUR`), sans aucune information sur les articles achetes chez Marc.
4. Saisir le code **`RET-XXXX`** dans le champ de validation et cliquer sur **`Valider la remise`**.
   - La commande passe dans son onglet **`Historique`** (*Remise terminee*).
5. Revenir sur l'**Onglet 1 (Julie -> `Mon profil`)** *(le rafraichissement s'effectue automatiquement au focus de l'onglet, ou via le bouton `Actualiser`)*.
6. Montrer l'etat intermediaire chez Julie :
   - Statut global passe a **`Retrait partiel (1/2 commerces)`** (la commande reste dans `En cours de retrait`) ;
   - *Le Fournil de Suzanne* affiche **`Retiré · HH:MM`** ;
   - *Epicerie Fine du Centre* affiche toujours **`À retirer`**.

**Ce qu'il faut dire :**
> "Chaque compte commercant est rattache exclusivement a sa propre boutique cote serveur. Suzanne ne voit que la part qui la concerne dans sa caisse. Lorsqu'elle saisit le code de retrait `RET-XXXX`, le back-end horodate uniquement ses articles : la commande globale reste `CONFIRMED` tant que le client n'est pas passe chez le second commercant, et Julie visualise immediatement dans son profil ce qui a deja ete retire et ce qu'il lui reste a recuperer."

---

### Etape 6 — Retrait final chez le second commercant 2/2 (Onglet 3 -> Onglet 1)

**Ce qu'il faut faire :**
1. Basculer sur l'**Onglet 3 (Marc — Epicerie Fine du Centre)** et ouvrir **`Retraits`**.
2. Montrer que pour Marc, la commande `CMD-XXXX` est toujours dans **`A preparer & remettre`**, avec **uniquement la Confiture de Fraises** (`4.80 EUR`).
3. Saisir le code **`RET-XXXX`** et cliquer sur **`Valider la remise`**.
4. Revenir sur l'**Onglet 1 (Julie -> `Mon profil`)**.
5. Montrer que la commande n'est plus dans `En cours de retrait` mais dans l'onglet **`Historique`**, avec le statut final **`Entièrement retirée`** (`2/2 récupérés`) et les deux cartes marquees `Retiré`.

**Ce qu'il faut dire :**
> "Chez Marc, la part de l'Epicerie Fine etait bien restee en attente. Des qu'il valide a son tour le retrait, toutes les boutiques etant servies, `cart-order-service` fait automatiquement passer la commande globale a l'etat terminal `COLLECTED`, qui bascule dans l'historique du profil citoyen."

---

### Etape 7 — Bonus : Gestion de stock temps reel en boutique (Onglet 2 -> Onglet 1)

**Ce qu'il faut faire :**
1. Dans l'**Onglet 2 (Suzanne -> `Stocks`)**, reapprovisionner la *Tartelette Citron Meringuee* (de `0` a `6`) ou augmenter un produit.
2. Revenir sur l'**Onglet 1 (Julie -> `Commerces`)** : le badge *"Epuise"* laisse place a la disponibilite immediate permettant l'ajout au panier.

**Ce qu'il faut dire :**
> "Les mises a jour de rayon cote commercant sont persistees immediatement dans `catalog-service` et visibles des le retour sur la vitrine client."

---

## 5. Remettre a zero entre deux demonstrations

Pour effacer les commandes creees pendant un essai et remettre les stocks exacts initiaux sans reconstruire les conteneurs :

```powershell
docker exec shoploc-postgres psql -U shoploc_user -d order_db -c "TRUNCATE TABLE order_items, orders CASCADE;"
docker exec shoploc-postgres psql -U shoploc_user -d catalog_db -c "TRUNCATE TABLE stock_reservations CASCADE; UPDATE products SET stock_quantity = CASE name WHEN 'Baguette Tradition Label Rouge' THEN 45 WHEN 'Croissant Pur Beurre AOP' THEN 30 WHEN 'Pain au Chocolat Feuilleté' THEN 4 WHEN 'Tartelette Citron Meringuée' THEN 0 WHEN 'Confiture de Fraises des Hauts-de-France' THEN 18 WHEN 'Jus de Pommes Artisanal 1L' THEN 25 ELSE stock_quantity END;"
```

---

## 6. Arret propre des serveurs en fin de session

1. Dans le terminal Vite : appuyer sur `Ctrl + C`.
2. Arreter les conteneurs Docker :
   ```powershell
   $env:FRONTEND_PORT="3001"
   docker compose -f microservices\shoploc-platform\docker-compose.yml down
   ```
   *(Ajouter `-v` uniquement si vous souhaitez aussi supprimer les volumes PostgreSQL et repartir d'une base vierge au prochain lancement.)*


---

## 7. Questions de la professeure PO (UX, metier et cas limites)

Cette section liste **34 questions concretes** qu'une Product Owner exigeante sur l'UX et les cas aux limites peut poser pendant la demonstration, avec une reponse honnete et alignee sur le comportement reel de l'application.

### A. Parcours visiteur, inscription et connexion

**1. Pourquoi un visiteur peut-il remplir son panier sans etre connecte, et que se passe-t-il s'il rafraichit la page (`F5`) ?**
- C'est un choix UX : permettre de decouvrir les boutiques et preparer son panier avant de demander un compte. Aujourd'hui, le panier visiteur est en memoire de page : s'il clique sur « Se connecter pour commander » dans le meme onglet, le panier est conserve ; en revanche, s'il recharge la page (`F5`) avant d'etre connecte, ce panier temporaire est perdu (amelioration prevue : sauvegarde locale ou panier persistant).

**2. Le bouton dit « Connexion / Inscription » : ou se trouve l'ecran pour creer un compte ?**
- Pour ce jalon MVP, seule la connexion est branchee dans l'interface afin de valider le parcours complet avec les comptes deja en base. Le point d'entree est pret dans la barre de navigation et le formulaire d'inscription citoyenne sera branche dans l'iteration suivante sur `/api/auth/register-citizen`.

**3. Que se passe-t-il si un utilisateur clique sur « Mot de passe oublie » ou se trompe de mot de passe ?**
- En cas d'erreur de saisie (`401`), un message clair « Adresse email ou mot de passe incorrect. » s'affiche sans effacer l'email saisi. La reinitialisation de mot de passe par email n'est pas encore implementee dans ce MVP.

**4. Si un vrai client ouvre un second onglet du meme navigateur (par exemple pour comparer deux boutiques), pourquoi se retrouve-t-il deconnecte dans le nouvel onglet ?**
- L'application utilise volontairement `sessionStorage` (isole par onglet) pour pouvoir afficher simultanement la cliente et les deux commercants sur un seul poste de soutenance sans changer de navigateur. En production reelle, le passage a une session partagee par navigateur (cookie `HttpOnly` / stockage partage) permettra au client de rester connecte sur tous ses onglets.

**5. Pourquoi l'URL reste-t-elle toujours `http://127.0.0.1:5173/` quand je passe de l'accueil a la connexion puis a « Mon profil » ? Que fait le bouton « Precedent » du navigateur ?**
- La navigation fonctionne aujourd'hui par etat interne React sans routeur d'URL. Le bouton « Precedent » du navigateur quitte donc la page au lieu de revenir a l'ecran precedent ; l'ajout de routes propres (`/`, `/connexion`, `/profil`, `/commercant`) fera partie de l'industrialisation front-end.

**6. Que voit un commercant qui essaie de se connecter alors qu'aucune boutique active ne lui est encore rattachee (dossier en attente ou rejet) ?**
- Le serveur renvoie `404` sur la recherche de boutique par proprietaire et l'interface bloque la connexion avec le message explicite : *"Aucune boutique active n'est rattachee a ce compte commercant."* Aucun ecran vide ni donnees d'un autre commercant ne sont accessibles.

**7. D'ou viennent le nom (« Julie Lemaire ») et la ville (« Lille ») affiches dans « Mon profil » ? Peut-on les modifier ?**
- Dans ce MVP, le service d'authentification ne stocke que l'adresse email et le role ; le nom affiche est deduit lisiblement de l'email et la commune est fixee sur Lille. L'edition de profil (telephone, adresse, preference de notification) est prevue dans un lot d'enrichissement du service profil.

---

### B. Catalogue, panier multi-boutiques et stocks

**8. Si Suzanne passe un produit a « Epuise » ou diminue son stock pendant que Julie regarde le catalogue, Julie le voit-elle tout de suite ?**
- L'interface recharge automatiquement les donnees des que l'onglet redevient actif (`focus`), et juste apres une commande. Si Julie reste sur son ecran sans le quitter puis tente de payer un article devenu epuise entre-temps, `catalog-service` bloque le checkout en `409 Conflict` et affiche l'erreur de stock insuffisant.

**9. Que se passe-t-il si deux clients ajoutent la derniere tartelette / le dernier pain au chocolat et paient exactement en meme temps ?**
- `catalog-service` applique un controle atomique sur le stock (`verrouillage optimiste` / condition en base) : le premier paiement est valide (`201`), le second est rejete proprement en `409 Conflict` sans que le stock ne passe jamais en negatif.

**10. Pourquoi le client ne peut-il pas ajouter plus de 4 pains au chocolat quand il n'en reste que 4 en stock ? Quel retour recoit-il ?**
- L'interface borne les quantites au stock reel connu : le bouton `+` sur la carte produit declenche un message d'alerte *"Stock maximum atteint (4)"*, et le bouton `+` dans le tiroir panier devient visuellement desactive (`cursor-not-allowed`).

**11. Et si Julie a deja mis `10` baguettes dans son panier avant que Suzanne ne reduise son stock a `2` ?**
- Comme la reservation de stock ne se fait qu'au moment de payer (pas au moment de mettre au panier), le clic sur *Confirmer et payer* est refuse par le back-end (`409`), aucun montant n'est debite et Julie est informee de l'insuffisance de stock.

**12. Comment supprimer rapidement un article ou vider un panier errone ?**
- Dans le tiroir panier, chaque ligne dispose d'un bouton poubelle pour retirer l'article d'un clic, ou d'un `-` qui supprime l'article a `0` (egalement disponible directement en surimpression sur la carte produit). Il n'y a pas encore de bouton global « Vider tout le panier » en un clic.

**13. Dans l'ecran « Stocks » du commercant, que se passe-t-il s'il tape une valeur negative ou un texte invalide ?**
- Le champ force une valeur entiere superieure ou egale a `0`. Si l'appel serveur echoue, l'interface annule l'affichage optimiste, remet l'ancienne quantite exacte et affiche une alerte.

**14. Si un client achete dans deux boutiques, voit-il clairement dans le panier quel produit vient de quelle boutique ?**
- Oui : le tiroir panier regroupe automatiquement les lignes par enseigne sous des en-tetes distincts (*Le Fournil de Suzanne*, *Epicerie Fine du Centre*) avant d'afficher le total global.

**15. Y a-t-il un minimum de commande ou un nombre maximum de boutiques par panier ?**
- Aucune restriction artificielle : le client peut commander a partir d'un seul produit et combiner librement plusieurs boutiques actives dans un meme paiement.

**16. Si le client ferme son navigateur tout de suite apres le paiement sans avoir note son code `RET-XXXX`, l'a-t-il perdu ?**
- Non. La commande etant persistee cote serveur, des que le client se reconnecte et ouvre **`Mon profil`**, il retrouve la commande dans **`En cours de retrait`** avec son code **`RET-XXXX`** bien en evidence.

---

### C. Paiement, refus bancaire et cas d'erreur

**17. Pourquoi voit-on une case « Simuler un refus bancaire (demo) » et « carte de test .... 1111 » dans le panier ? Ce n'est pas credible pour un vrai utilisateur.**
- C'est effectivement un commutateur technique provisoire ajoute pour piloter le simulateur bancaire `bank-mock` durant la soutenance et prouver le rollback 2PC en direct. Il sera supprime et remplace par un vrai formulaire de carte / prestataire de paiement (PSP) avant toute mise en ligne publique.

**18. Lorsqu'un paiement est refuse (HTTP 402), la commande disparait-elle completement ou en reste-t-il une trace ?**
- Cote commercant, la tentative refusee est filtree pour ne pas polluer l'ecran `Retraits`. Cote client, la tentative compensee reste tracee a l'etat `RELEASED` dans `Mon profil` -> `Historique` avec le badge **`Paiement refuse / Annulee`**, pour que le client sache qu'il n'a pas ete valide ni debite.

**19. Apres un refus bancaire, mon panier est-il vide ? Dois-je tout recommencer ?**
- Non, le panier est integralement conserve. L'utilisateur peut decocher ou corriger son moyen de paiement et retenter immediatement sans perdre ses articles.

**20. Que se passe-t-il si le service bancaire ou le catalogue devient indisponible en plein milieu du paiement ?**
- L'orchestrateur 2PC ne confirme jamais une commande sans accord complet des deux parties : les stocks eventuellement pre-reserves sont liberes par compensation et le client recoit un message d'erreur explicite lui indiquant qu'aucun debit n'a ete confirme.

**21. Un client qui change d'avis apres avoir paye (`CONFIRMED`) peut-il annuler lui-meme sa commande depuis « Mon profil » ?**
- Pas dans cette version : une fois la commande payee et confirmee, elle est attendue en preparation chez les commercants. Le workflow d'annulation / remboursement apres confirmation (avec delai limite avant preparation) reste a concevoir pour un sprint ulterieur.

**22. Comment l'argent d'un paiement multi-boutiques est-il ensuite reparti entre Suzanne et Marc ?**
- Dans ce MVP, le client realise un paiement unique du total global valide par `bank-mock`. La ventilation comptable et le reversement individuel par commercant (paiement scinde type Stripe Connect / Mangopay) ne font pas encore partie de ce prototype.

---

### D. Retrait en boutique, comptoir commercant et fraude

**23. Deux clients peuvent-ils se retrouver avec le meme code court `RET-XXXX` ?**
- `RET-XXXX` reprend les 4 premiers caracteres hexadecimaux de l'UUID unique de commande (`65 536` combinaisons possibles). Sur des commandes actives en meme temps dans un commerce de quartier, le risque de collision est faible, mais en montee en charge il faudra passer a 6 caracteres ou valider par scan du jeton signe deja supporte cote `auth-service`.

**24. Si le commercant tape `ret-4f6b` en minuscules ou avec un espace par inadvertance, le retrait fonctionne-t-il quand meme ?**
- Oui, l'interface applique un nettoyage automatique (`trim()` + mise en majuscules) avant comparaison et validation.

**25. Que se passe-t-il si Suzanne saisit le code de retrait d'une autre commande ou tape un code au hasard ?**
- La saisie est bloquee immediatement devant le comptoir avec un message rouge **`Code de retrait invalide.`** ; aucun appel serveur n'est valide et la commande reste en attente.

**26. Que se passe-t-il si Suzanne clique deux fois vite sur « Valider la remise » ou tente de revalider une commande deja retiree ?**
- Le bouton se desactive pendant l'appel (`Validation...`), puis la commande bascule dans `Historique`. Meme en cas d'appel concurrent ou force, `cart-order-service` rejette la seconde remise sur la meme boutique avec une erreur HTTP **`409 Conflict`**.

**27. Suzanne peut-elle deviner ce que Julie a achete chez Marc ou voir le total global de la commande ?**
- Non. Dans le tableau de bord de Suzanne, seuls ses propres articles sont listes et le montant affiche est strictement le **`Total boutique`** correspondant a sa part.

**28. Comment le commercant sait-il a qui remettre le colis sans confondre deux personnes ?**
- Chaque carte affiche la reference `CMD-XXXX`, les articles exacts a preparer et l'heure de commande ; au comptoir, c'est la presentation du code secret **`RET-XXXX`** affiche sur le telephone du client (dans `Mon profil`) qui authentifie la remise.

**29. Si Julie retire chez Suzanne le matin a 10h05 et chez Marc l'apres-midi a 14h20, que voit-elle entre les deux passages ?**
- Entre les deux passages, sa commande reste dans **`En cours de retrait`** avec le badge jaune **`Retrait partiel (1/2 commerces)`**, la carte de Suzanne affichee **`Retire · 10:05`** et celle de Marc toujours **`A retirer`**. Des que Marc valide a 14h20, la commande passe dans **`Historique`** avec le statut **`Entierement retiree`**.

**30. Que se passe-t-il si Julie recupere son pain chez Suzanne mais oublie de passer chez Marc avant la fermeture ?**
- La commande reste proprement a l'etat `CONFIRMED` (`Retrait partiel 1/2`), Marc voit toujours le lot en attente le lendemain sans perte de donnee. La gestion d'un delai d'expiration automatique ou de relance par notification n'est pas encore implementee.

**31. Le client peut-il commander a 22h quand la boulangerie est fermee ? Y a-t-il un choix d'horaire de retrait ?**
- Les horaires d'ouverture sont affiches a titre informatif sur chaque boutique et sur le suivi de commande, mais il n'existe pas encore de blocage par tranche horaire ni de selecteur de creneau de retrait.

**32. Quand Julie passe commande, est-ce que l'ecran « Retraits » de Suzanne bipe ou s'actualise sans toucher a la souris ?**
- Pas en temps reel automatique par WebSocket : les donnees sont rechargees a l'ouverture de l'onglet `Retraits` ou des que la fenetre/onglet retrouve le focus. Un commercant qui garde la page figee en caisse sans changer d'onglet doit cliquer sur `Retraits` (ou changer d'onglet) pour rafraichir.

**33. Un commercant qui a 40 commandes peut-il retrouver rapidement un client a l'oral ?**
- Oui, la barre de recherche dans `Retraits` filtre instantanement par **reference `CMD-XXXX`**, par **code de retrait `RET-XXXX`** ou par **nom du client**.

**34. Un commercant peut-il ajouter un nouveau produit saisonnier ou changer le prix d'un croissant depuis l'interface ?**
- Pas depuis l'interface web actuelle : l'ecran `Stocks` permet uniquement d'ajuster rapidement les quantites disponibles en rayon (bouton `-`/`+` ou saisie directe). L'ajout/edition de fiches produits et prix passe pour l'instant par l'API `merchant-catalog-service`.

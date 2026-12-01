# Compte rendu TP PetitPanier — KOUAKOU / EBOKE

Systèmes utilisés : macOS (Terminal et Visual Studio Code, Docker Desktop)

## Palier 1
1.1 : Le bloc Client est la commande docker que l'on tape, le bloc Server est le moteur (Docker Desktop) qui construit les images et fait tourner les conteneurs. Un bloc Server absent signifie que Docker Desktop n'est pas lancé.
1.2 : Dans -p 8080:80, 8080 est le port de ma machine (le Mac) et 80 le port du conteneur.
1.3 : L'image est un modèle figé, le conteneur en est une instance qui tourne. Après docker rm, le conteneur a disparu mais l'image nginx:alpine est restée.

## Palier 2
2.2 : Non, EXPOSE 8080 ne suffit pas. Il documente seulement le port d'écoute du conteneur sans le publier sur la machine. Il faut publier le port au lancement avec -p 8080:8080.

2.3 : Le point final de docker build indique le contexte de construction, c'est-à-dire le dossier envoyé à Docker (il contient index.html et le Dockerfile). On utilise -p 8080:8080 et non -p 8080:80 car l'image nginx-unprivileged écoute sur le port 8080 dans le conteneur, alors que nginx:alpine écoutait sur le port 80.

2.4 : Après le build, la page affichait encore la 1.0 car un conteneur est créé à partir d'une image figée : construire une nouvelle image ne modifie pas un conteneur déjà lancé. Commandes utilisées : docker build -t petitpanier:2.0 . puis docker rm -f petitpanier et docker run --name petitpanier -d -p 8080:8080 petitpanier:2.0.

## Palier 3
3.2 : Up signifie que le processus est démarré, Up (healthy) signifie que le service répond au healthcheck du compose.yaml (wget toutes les 10 s). Mon conteneur est d'abord passé en unhealthy : docker inspect montrait « Connection refused » à chaque essai. Hypothèse : wget sur localhost n'atteignait pas nginx (probablement une résolution IPv6). Preuve : docker compose exec app wget sur localhost échoue, alors que sur 127.0.0.1 la page s'affiche. J'ai remplacé localhost par 127.0.0.1 dans le healthcheck, et le statut est passé à healthy.

3.3 : La seconde commande échoue car, dans ce conteneur temporaire, localhost désigne le conteneur lui-même, où rien n'écoute sur le port 8080. app est le nom du service Compose, que le réseau petitpanier_default résout vers l'adresse du conteneur de l'application.

## Palier 4
4.1 : kind load est nécessaire car le cluster kind tourne dans un conteneur Docker avec son propre stock d'images, qui ne voit pas celles de ma machine. En entreprise, on publie les images dans un registre et le cluster les télécharge de là.

4.2 : Les labels app: petitpanier relient le Deployment à ses Pods et le Service aux Pods à viser. Si le selector du Service était différent, aucun Pod ne correspondrait : le Service n'aurait aucun endpoint et le site serait inaccessible.

4.3 : L'adresse dans ENDPOINTS est l'IP interne du Pod, vers laquelle le Service envoie le trafic. Le Service est de type ClusterIP, donc il n'est joignable que depuis l'intérieur du cluster : port-forward crée un tunnel temporaire depuis ma machine.

## Palier 5
5.1 : Mes 3 Pods tournent tous sur le même nœud (petitpanier-control-plane), car le cluster kind n'en contient qu'un. On ne peut donc pas parler de haute disponibilité : si le nœud tombe, les 3 Pods tombent avec lui.

5.2 : C'est le Deployment (via son ReplicaSet) qui a recréé le Pod. Il compare en permanence l'état réel (2 Pods après la suppression) à l'état désiré (replicas: 3) et corrige l'écart en créant un nouveau Pod.

5.3 : Dans kubectl set image deployment/petitpanier web=petitpanier:2.0, web est le nom du conteneur dans le Pod (champ name: web du deployment.yaml) : il indique quel conteneur reçoit la nouvelle image. rollout history affichait 2 révisions avant le undo (1 pour l'image 1.0, 2 pour l'image 2.0). La mise à jour s'est faite Pod par Pod, sans coupure, et rollout undo a rétabli la version 1.0.

## Palier 6 — tableau de diagnostic
| Panne | Symptôme | Hypothèse | Commande de preuve et résultat | Correction |
|---|---|---|---|---|


| promo-1 | ImagePullBackOff (Pod 0/1) | Le tag de l'image n'existe pas (faute de frappe) | kubectl describe pod : Events « Failed to pull image "petitpanier:1.O" ... repository does not exist » | Remplacer 1.O (lettre O) par 1.0 (zéro) dans l'image, puis kubectl apply : Pod Running 1/1 |

| promo-2 | Error puis CrashLoopBackOff, RESTARTS qui augmente (0/1) | L'application démarre puis plante (exit 1) | kubectl logs --previous : « ERREUR : variable PROMO_CODE absente » | Suppression de la ligne command du YAML, puis kubectl apply : Pod Running 1/1 |

| promo-3 | Pods Running 1/1 mais site inaccessible (port-forward : timed out waiting for the condition) | Le selector du Service ne correspond à aucun label de Pod | kubectl get endpoints promo-3 : `<none>` ; Selector app=promo-three contre labels app=promo-3 | Remplacer promo-three par promo-3 dans le selector du Service, puis kubectl apply : 2 endpoints, page accessible |

6.2 (--previous) : kubectl logs sans --previous affiche le conteneur actuel, qui vient d'être relancé et n'a souvent encore rien écrit, donc il peut être vide. Le message d'erreur a été écrit par le conteneur précédent, déjà arrêté : --previous permet de le lire.

6.3 (pourquoi Running mais inaccessible) : Les Pods tournaient correctement, mais le Service les trouve grâce à son selector. Ce selector (app=promo-three) ne correspondait à aucun label de Pod (app=promo-3), donc la liste des endpoints était vide et aucun trafic n'était envoyé aux Pods.

## Palier 7
| Étape | Commande | Si échec |
|---|---|---|
| build | docker build -t petitpanier:2.0 . | Le pipeline s'arrête : aucune image n'est produite, rien n'est publié ni déployé. |
| test | docker compose ps (état healthy) | Le pipeline s'arrête : l'image n'est pas publiée, la version cassée n'arrive pas en production. |
| publish | kind load docker-image petitpanier:2.0 --name petitpanier | L'image n'est pas disponible pour le cluster : le déploiement ne peut pas démarrer. |
| deploy | kubectl set image deployment/petitpanier web=petitpanier:2.0 | L'ancienne version continue de tourner, et on peut revenir en arrière avec kubectl rollout undo. |

7.1 : Un pipeline tague l'image avec l'identifiant du commit (par exemple petitpanier:a1b2c3d) plutôt qu'avec latest, car chaque tag est unique et pointe vers un code précis. On sait ainsi exactement quelle version tourne et on peut revenir en arrière sans ambiguïté. Avec latest, on ne sait pas quelle version est déployée. Au 5.3, rollout undo a fonctionné justement parce que chaque version avait son propre tag (1.0 et 2.0).

: Workflow n8n : Webhook GitLab (déclencheur : reçoit le résultat du pipeline) → IF statut = failed (condition) → Message Slack dans #petitpanier-ops (action : prévient l'équipe DevOps du déploiement en échec, avec le nom du projet et le lien du pipeline). Si le statut n'est pas failed, le workflow s'arrête. Les identifiants (token Slack, secret du webhook) sont stockés dans les Credentials de n8n (coffre chiffré), jamais en clair dans le workflow ni dans le dépôt Git.




## Défis réalisés

Défi 4 : Events du Pod : Scheduled (le scheduler choisit le nœud), Pulled (image « already present on machine » grâce à kind load et IfNotPresent), Created (le conteneur web est créé), Started (nginx démarre). Un Warning « Readiness probe failed » apparaît au démarrage : nginx n'écoutait pas encore, le Pod est resté non prêt (0/1) jusqu'à la réussite de la probe.
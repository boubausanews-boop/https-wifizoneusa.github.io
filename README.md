WIFI ZONE USA — Portal for MikroTik Hotspot (Trial 1h)

Fichiers:
- index.html : page publicitaire + compte à rebours (15s) + bouton redirigeant vers http://login
- styles.css : styles simples et responsive

Déploiement sur GitHub Pages:
1. Crée un dépôt public nommé: wifizoneusa.github.io
2. Décompresse les fichiers et upload 'index.html' et 'styles.css' à la racine du dépôt (Add file -> Upload files)
3. Commit et attends quelques secondes.
4. Le site sera disponible à: https://wifizoneusa.github.io

MikroTik (résumé):
- Active Hotspot et configure trial-uptime=1h sur le profile.
- Ajoute le domaine 'wifizoneusa.github.io' au walled-garden pour permettre l'accès avant authentification:
  /ip hotspot walled-garden add dst-host=wifizoneusa.github.io action=allow
- Vérifie que la page redirige vers 'http://login' (MikroTik captive keyword) pour lancer le trial.

Remarque:
- Remplace l'emplacement publicitaire dans index.html par ton code AdSense réel avant la mise en production.
- Si tu veux, je peux te fournir les commandes MikroTik exactes pour ton modèle RB951.

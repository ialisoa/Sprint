# TestFramework_S5

Ce projet contient l'application de test pour valider la librairie du framework (`Framework_S5`).

## Lancement / Déploiement

1. Assurez-vous d'avoir Tomcat 10.x installé et configuré.
2. Mettez à jour le chemin `TOMCAT_WEBAPPS` dans `deploy.bat` si nécessaire.
3. Construisez la librairie dans `Framework_S5` (exécuter `Framework_S5\deploy.bat`).
4. Déployez cette appli de test (exécuter `testFramework_S5\deploy.bat`).
5. Accédez à l'application: `http://localhost:8080/TestFramework/`.

## Structure

- `src/main/webapp/` contient les ressources web (HTML, WEB-INF, etc.).
- `lib/` contient les dépendances packagées dans le WAR (ex: `FrameworkServlet.jar`).
- `deploy.bat` automatise la génération du WAR et le déploiement dans Tomcat.

## Remarques

- Le mapping de la servlet côté framework doit être correctement configuré (annotation ou `web.xml`) pour pouvoir être appelé depuis l'appli de test.

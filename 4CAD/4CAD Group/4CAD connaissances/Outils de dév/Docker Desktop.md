// docker-cheatsheet.ts

export const dockerCheatsheetHtml = `
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <title>Mémo Docker Desktop</title>
  <style>
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.5;
      padding: 1.5rem;
      max-width: 900px;
      margin: 0 auto;
      background: #0b1020;
      color: #e5e7eb;
    }
    h1, h2, h3 {
      color: #f9fafb;
      margin-top: 1.5rem;
    }
    h1 {
      border-bottom: 1px solid #374151;
      padding-bottom: 0.5rem;
    }
    code {
      font-family: "JetBrains Mono", "Fira Code", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      background: #111827;
      padding: 0.15rem 0.35rem;
      border-radius: 4px;
      font-size: 0.9rem;
    }
    pre {
      background: #020617;
      border-radius: 6px;
      padding: 0.75rem 1rem;
      overflow-x: auto;
      border: 1px solid #1f2937;
      margin: 0.5rem 0 1rem 0;
    }
    pre code {
      background: transparent;
      padding: 0;
    }
    ul {
      margin: 0.25rem 0 0.75rem 1.25rem;
    }
    .section {
      margin-bottom: 1.25rem;
    }
    .hint {
      font-size: 0.85rem;
      color: #9ca3af;
      margin-top: 0.25rem;
    }
  </style>
</head>
<body>
  <h1>🐳 Mémo Docker Desktop – commandes essentielles</h1>

  <div class="section">
    <h2>1. Voir containers, images, volumes</h2>

    <h3>Containers</h3>
    <pre><code>docker ps          # containers en cours d'exécution
docker ps -a       # tous les containers (y compris arrêtés)</code></pre>

    <h3>Images</h3>
    <pre><code>docker images      # images locales</code></pre>

    <h3>Volumes</h3>
    <pre><code>docker volume ls   # volumes Docker</code></pre>
  </div>

  <div class="section">
    <h2>2. Lancer, arrêter, redémarrer un container</h2>

    <pre><code>docker run -d -p 8080:80 --name mon_container mon_image
docker start mon_container
docker stop mon_container
docker restart mon_container</code></pre>

    <p class="hint">
      <code>-p 8080:80</code> : port hôte 8080 → port 80 du container.
    </p>
  </div>

  <div class="section">
    <h2>3. Changer les ports d'un container</h2>
    <p>On ne peut pas modifier le mapping de ports d'un container déjà créé : il faut le recréer.</p>

    <pre><code>docker stop mon_container
docker rm mon_container
docker run -d -p 9090:80 --name mon_container mon_image</code></pre>
  </div>

  <div class="section">
    <h2>4. Logs et shell dans un container</h2>

    <h3>Voir les logs</h3>
    <pre><code>docker logs mon_container
docker logs -f mon_container   # suivi en temps réel</code></pre>

    <h3>Entrer dans le container</h3>
    <pre><code>docker exec -it mon_container bash
# ou si bash n'est pas dispo
docker exec -it mon_container sh</code></pre>
  </div>

  <div class="section">
    <h2>5. Nettoyage : containers, images, système</h2>

    <h3>Supprimer un container / une image</h3>
    <pre><code>docker rm mon_container
docker rmi mon_image</code></pre>

    <h3>Tout nettoyer (dangereux)</h3>
    <pre><code>docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker rmi $(docker images -q)</code></pre>

    <h3>Prune (nettoyage intelligent)</h3>
    <pre><code>docker system prune</code></pre>
  </div>

  <div class="section">
    <h2>6. Docker Compose (si utilisé)</h2>

    <pre><code>docker compose up -d        # lancer en arrière-plan
docker compose down         # arrêter et supprimer les containers
docker compose up -d --build  # rebuild + relance</code></pre>
  </div>

  <div class="section">
    <h2>7. Copie de fichiers</h2>

    <h3>Host → Container</h3>
    <pre><code>docker cp ./fichier.txt mon_container:/app/</code></pre>

    <h3>Container → Host</h3>
    <pre><code>docker cp mon_container:/app/logs.txt ./</code></pre>
  </div>

  <div class="section">
    <h2>8. Inspecter</h2>

    <pre><code>docker inspect mon_container
docker inspect mon_image</code></pre>
  </div>
</body>
</html>
`;

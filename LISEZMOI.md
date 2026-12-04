# Now Playing : écran Spotify pour iPad

Une web app (PWA) plein écran qui affiche ce qui joue sur Spotify, avec les contrôles.

## Installation (une seule fois, environ 10 minutes)

1. **Héberger** : crée un dépôt GitHub public (ex. `now-playing`), téléverse tous ces fichiers,
   puis va dans Settings → Pages → Source : `main` / root. L'adresse sera
   `https://TONNOM.github.io/now-playing/`.
2. **App Spotify** : sur https://developer.spotify.com/dashboard, clique « Create app ».
   - Redirect URI : `https://TONNOM.github.io/now-playing/` (avec le `/` final)
   - API : coche « Web API »
   - Copie le **Client ID**.
3. **Sur l'iPad** : ouvre l'adresse dans Safari, puis Partager → « Sur l'écran d'accueil ».
   Ouvre l'app depuis l'icône, colle le Client ID et connecte-toi.

## À savoir
- Il faut Spotify Premium (exigé par Spotify pour l'API et pour les contrôles).
- Garder l'écran allumé : l'app le demande automatiquement. Sinon, Réglages → Luminosité et affichage → Verrouillage auto → Jamais.
- Pour cacher la barre d'état : Réglages → Accessibilité → Accès guidé (optionnel).
- Les trois petits points en bas à droite ouvrent les réglages (déconnexion, changer de Client ID).
- Démo sans compte : ajoute `?demo` à l'adresse.

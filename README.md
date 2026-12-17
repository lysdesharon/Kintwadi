# Kintwadi

Application de tontine (kikongo : « ensemble »). Ouvrir une tontine, suivre les cotisations par Mobile Money, l'ordre des bénéficiaires et le compte à rebours de chaque tour. Kintwadi retient 3 % du gain.

Version actuelle : démonstration (données locales, paiements simulés). Fichier unique `index.html`, sans dépendance de build.

Configuration publique dans le bloc `CONFIG` de `index.html` (URL Supabase, clé anon, base API Mobile Money). Aucune clé secrète dans le front.

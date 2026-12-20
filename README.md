# Macrorify Android

Version Android emballée de l’interface HTML fournie. L’application utilise un `WebView` local : aucune connexion Internet n’est nécessaire pour afficher l’interface.

## Compilation locale

Le projet nécessite Java 17 et le SDK Android avec le niveau 35.

```bash
./gradlew assembleDebug
```

L’APK sera disponible dans `app/build/outputs/apk/debug/app-debug.apk`.

## Compilation sur GitHub

1. Créer un dépôt GitHub vide.
2. Copier le contenu de ce dossier dans le dépôt et pousser sur `main`.
3. Ouvrir l’onglet **Actions**.
4. Le workflow **Build Android APK** compile l’application automatiquement.
5. Télécharger `macrorify-debug-apk` dans la section **Artifacts** du run terminé.

Cette version produit un APK debug non signé pour les tests. Une publication Play Store nécessite ensuite une clé de signature et un workflow release séparé.

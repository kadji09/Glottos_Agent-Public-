# Guide utilisateur — Glottos Agent V2.0.1

Ce dossier contient l’application Windows, l’application Android et les archives des plugins.

## Installer l’application

### Windows

Lancez `pc/Glottos-Setup-2.0.1-x64.exe` puis suivez l’assistant. Une version portable est aussi disponible dans `pc/portable/` : lancez `Glottos Agent.exe`.

Le Setup n’est pas signé numériquement; Windows peut afficher un avertissement d’éditeur inconnu.

### Android

Installez `mobile/Glottos-Agent-V2-2.0.1-Android-debug.apk`. Android peut demander d’autoriser l’installation depuis la source utilisée. Cette version mobile se connecte à un agent Glottos qui tourne sur votre ordinateur ou sur un serveur accessible.

## Choisir un modèle

Vous pouvez utiliser un fournisseur en ligne ou faire tourner un modèle local. Pour ajouter un modèle en ligne, Internet est nécessaire. La clé API se configure dans Glottos et n’est pas conservée dans le navigateur.

### Groq — option avec accès gratuit limité

1. Créez une clé sur [la console Groq](https://console.groq.com/keys).
2. Dans Glottos, ouvrez **Paramètres → Plugins** et activez le plugin **groq**.
3. Ouvrez **Modèles → Ajouter un modèle → Modèle API**, choisissez **groq**, collez la clé et sélectionnez **Vérifier la clé et rechercher les modèles**.
4. Choisissez le ou les modèles souhaités et ajoutez la sélection.

Groq propose un palier gratuit soumis à des limites d’utilisation. Ces limites dépendent du modèle et du compte; consultez les [limites actuelles](https://console.groq.com/docs/rate-limits) et les [conditions de facturation](https://console.groq.com/docs/billing-faqs).

### Cerebras — crédit d’essai

Activez **cerebras** dans **Paramètres → Plugins**, puis ajoutez-le depuis **Modèles → Ajouter un modèle → Modèle API**, comme pour Groq. Créez une clé sur [Cerebras Cloud](https://cloud.cerebras.ai/).

Au moment de rédiger ce guide, Cerebras propose un crédit promotionnel unique de 5 $ après ajout d’un moyen de paiement valide. Il expire après 30 jours; l’accès s’interrompt lorsque le crédit est épuisé ou expiré. Il n’y a pas de passage automatique au payant; il faut acheter des crédits séparément pour continuer. Ce n’est donc pas un accès gratuit permanent. Vérifiez les [conditions et tarifs Cerebras](https://www.cerebras.ai/pricing), qui peuvent évoluer.

### Modèle local — sans clé API

Le plugin **llamacpp** exécute un modèle sur votre ordinateur. Il n’y a pas de frais d’API; la vitesse dépend du processeur, de la mémoire et du GPU de l’ordinateur.

1. Dans **Paramètres → Plugins**, activez **llamacpp**. Si le runtime nécessaire manque, Glottos le prépare et affiche la progression.
2. Dans **Modèles → Ajouter un modèle → Modèle local**, choisissez **LLM**, puis le fournisseur **llamacpp**.
3. Sélectionnez un fichier de modèle au format `.gguf`, donnez-lui un nom puis cliquez sur **Vérifier et ajouter**.
4. Pour régler l’utilisation du processeur ou du GPU, ouvrez **Configurer** sur la fiche du modèle local.

Le modèle est exécuté localement. Les outils ou plugins que vous utilisez peuvent toutefois contacter des services externes selon leur fonction.

## Connecter l’application Android à l’agent PC

1. Dans Glottos sur le PC, activez les plugins **mobile_core** et **localmobile_server** dans **Paramètres → Plugins**.
2. Démarrez le serveur mobile local depuis Glottos avec l’outil `mobile_local_server_start` (port par défaut : `8766`).
3. Connectez le téléphone au même réseau local que le PC.
4. Dans l’application Android, ouvrez **Paramètres → Connexion serveur**, choisissez **Local**, indiquez l’adresse IP du PC et le port `8766`, puis utilisez le test de connexion.

Pour une connexion par Tailscale, installez et connectez Tailscale sur le PC et le téléphone, activez le plugin **tailscale_server** et choisissez **Tailscale** dans les paramètres de connexion du téléphone.

## Importer un plugin

Les 59 archives ZIP de `plugins/` sont chiffrées. Dans l’application PC, ouvrez **Paramètres → Plugins** et importez l’archive voulue. Les clés nécessaires sont déjà configurées dans Glottos; ne les partagez pas.


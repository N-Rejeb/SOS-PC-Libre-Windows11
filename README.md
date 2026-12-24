
SOS PC Libre — Manuel de Survie Windows 11

Votre PC portable Windows 11 n'est pas en panne matérielle. Ce dépôt documente la solution définitive aux écrans bleus DPC_WATCHDOG_VIOLATION (0x133) et erreurs critiques Kernel-Power 41 causés par l'écrasement automatique des pilotes et le démarrage hybride sur les PC portables hybrides (AMD Ryzen + NVIDIA sans commutateur MUX, notamment ASUS TUF Gaming A15 / ROG).
📖 Lire le manifeste complet sur Substack : Votre PC Windows 11 n'est pas en panne

🔍 Symptômes diagnostiqués

• Écran bleu DPC_WATCHDOG_VIOLATION (0x00000133) au démarrage à froid.
• Erreur critique ID 41 (Kernel-Power) dans l'Observateur d'événements Windows.
• Absence d'événement ID 13 (Kernel-General) avant l'arrêt précédent (signe d'un arrêt hybride Fast Startup incomplet sur le bus PCIe / contrôleur GPIO AMD AMDI0040).

🛠️ Protocole de Sauvetage (PowerShell Administrateur)


1. Désactiver définitivement le Démarrage rapide (Fast Startup)

powercfg -h off

2. Réinstaller les pilotes certifiés par le constructeur (OEM)

Téléchargez uniquement les pilotes Chipset, iGPU (AMD/Intel) et dGPU (NVIDIA) depuis la page support officielle du modèle exact de votre PC.
Note : Si le système est déjà trop corrompu par des mises à jour successives, effectuez d'abord une réinstallation propre de Windows 11 (24H2 ou 25H2) avant d'appliquer ce protocole.

3. Verrouiller Windows Update (empêcher le passage à 26H2 et l'écrasement des pilotes)

Dans PowerShell (Administrateur), exécutez ces 5 commandes :
Consultez et téléchargez le script complet de verrouillage dans le fichier verrouillage.ps1 de ce dépôt.
4. Vérifier la santé du système : Exécutez Get-WinEvent -LogName System pour confirmer l'absence d'erreurs critiques (ID 41) et la présence d'arrêts complets propres (ID 13).
Règle d'or : Créez un point de restauration système sain et ignorez les mises à jour facultatives de pilotes dans Windows Update.

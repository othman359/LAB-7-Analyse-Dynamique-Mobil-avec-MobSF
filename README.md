# LAB-7-Analyse-Dynamique-Mobil-avec-MobSF

Étape 1 et 2 : Création de l’émulateur AVD sans Play Store , Cloner MobSF pour utiliser les scripts AVD officiels
Cette étape consiste à créer un environnement Android virtuel propre pour l’analyse de sécurité.
Le choix d’une image système sans Google Play Store est important, car elle permet un meilleur contrôle de l’émulateur et facilite l’accès root nécessaire pour certaines analyses dynamiques.
L’utilisation d’API 29 ou 30 garantit une bonne compatibilité avec les outils MobSF ainsi qu’avec l’application cible.  
<img width="1857" height="1005" alt="image" src="https://github.com/user-attachments/assets/1c542991-8ecb-4c10-8100-081a6d94c7af" />

Étape 3 : Lancement de l’émulateur avec le script MobSF (rooté & prêt pour l’analyse
Le script fourni par MobSF démarre automatiquement l’émulateur Android et applique les configurations nécessaires à l’analyse dynamique.
Il prépare notamment l’environnement rooté, indispensable pour observer le comportement interne de l’application, intercepter certaines actions et effectuer une analyse plus approfondie.
<img width="937" height="134" alt="image" src="https://github.com/user-attachments/assets/b17d3925-fd32-41d3-9012-e472956c2a61" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c378b57d-814f-4da0-a4d5-c5d0f102dd12" />

Étape 4 : Installation et lancement de MobSF via Docker 
Cette étape consiste à déployer et lancer MobSF (Mobile Security Framework) via Docker pour préparer l’analyse de sécurité d’applications mobiles.
<img width="1919" height="445" alt="image" src="https://github.com/user-attachments/assets/d05a9524-6ae3-444a-838b-0106d9fc9566" />
<img width="824" height="398" alt="image" src="https://github.com/user-attachments/assets/d373fb6a-d952-408f-ba85-687985ce6da9" />

Étape 5 : Téléchargement de l’APK DIVA (y a juste le téléchargement )

Étape 6 : Analyse Statique + Dynamique de DIVA : 

<img width="1919" height="896" alt="image" src="https://github.com/user-attachments/assets/41b81ba5-dbd0-4503-8465-8be14e223bff" />
<img width="510" height="786" alt="image" src="https://github.com/user-attachments/assets/761083de-4b1a-4792-96a9-b4f7da1fc8ad" />










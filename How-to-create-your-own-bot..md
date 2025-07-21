Allez sur le site : https://discord.com/developers/docs/intro et connectez vous ou créez un compte.
1. Sélectionnez "Application"

<img width="450" alt="Sélection Application" src="https://github.com/user-attachments/assets/5514984d-87e1-49e7-8654-fcfd53ccd18b" />

2. Cliquez sur "New Application"

<img width="450" alt="Nouvelle Application" src="https://github.com/user-attachments/assets/f7919d02-36e8-4f24-ae97-403660f6da4d" />

3. Nommez l'application, acceptez les conditions, puis cliquez sur "Create"

<img width="450" alt="Nommer l'app" src="https://github.com/user-attachments/assets/4cd28879-8853-4c0e-8b19-a6638d728c67" />

4. Sélectionnez l'onglet "Bot"

<img width="450" alt="Onglet Bot" src="https://github.com/user-attachments/assets/ab9b61cb-dd70-48c3-afc8-d017e7a9dc0f" />

5. Activez les options dans "Authorization Flow" :

* Public Bot
* Presence Intent
* Server Members Intent
*  Message Content Intent
* Cliquez sur "Save"

<img width="450" alt="Autorisations du bot" src="https://github.com/user-attachments/assets/4c02510e-75e0-44aa-8679-ed8072606dd7" />

6. Cliquez sur "Reset Token" et copiez le token (vous en aurez besoin dans le fichier .env)

<img width="450" alt="Reset Token" src="https://github.com/user-attachments/assets/6b986e6d-7c91-490b-be75-56d49b9be586" />

7. Sélectionnez "General Information" et copiez l'Application ID

<img width="450" alt="Application ID" src="https://github.com/user-attachments/assets/6be4f8ab-1e6f-45f2-a948-f143fb28c918" />

8. Autorisez le bot dans un serveur :

Ouvrez une page web avec ce lien en remplaçant {AppId} par votre Application ID :

```
https://discord.com/oauth2/authorize?client_id={AppId}&scope=bot&permissions=395137117248
```

Le bot est maintenant prêt. Suivez le reste du tutoriel pour activer et configurer le bot.
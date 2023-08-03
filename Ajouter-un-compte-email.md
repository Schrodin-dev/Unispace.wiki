Afin de pouvoir tester les fonctionnalités nécessitant un email, par exemple les vérifications de compte, les mots de passe oubliés ou encore les annonces, vous devez configurer le serveur mail. En développement, vous pouvez utiliser des outils tels que [Ethereal.email](https://ethereal.email/).

Cette section explique pas à pas comment configurer un serveur de mail de test rapidement.

Dans [Ethereal.email](https://ethereal.email/), cliquez sur le bouton "Create Ethereal account" :
![image](https://github.com/Schrodin-dev/Unispace/assets/58651523/caffd58d-d992-4ba9-8558-2be66f2d8264)

Ceci devrait vous diriger directement vers cette page :
![image](https://github.com/Schrodin-dev/Unispace/assets/58651523/11f7359f-016e-4d13-adbe-b57a353afd6b)

Sur cette page, vous retrouverez les informations que vous allez rentrer dans la configuration du backend. 
La configuration se trouve ici [backend/config/mail.json](../tree/main/backend/config/mail.json)

Les informations à remplir sont :

| Informations fournies par Ethereal.email | Champ correspondant dans le fichier de configuration |
|------------------------------------------|------------------------------------------------------|
| host                                     | host                                                 |
| port                                     | port                                                 |
| user                                     | user                                                 |
| pass                                     | password                                             |


Pour le champ secure, indiquez `"secure": false`.

Ainsi, avez l'exemple de la configuration fournie par Ethereal.email, nous avons le fichier `mail.json` suivant :
```json
{
  "host": "smtp.ethereal.email",
  "port": 587,
  "secure": false,
  "user": "daron.gleason47@ethereal.email",
  "password": "TZv48EVNGsxRfSeDFc"
}
```

Enfin, pour voir les mails "envoyés" (ils ne le sont pas réellement), cliquez sur le bouton "Open Mailbox", ce qui va vous rediriger vers cette page :
![image](https://github.com/Schrodin-dev/Unispace/assets/58651523/2f78bf26-62ad-48e3-a331-3955ce624ff7)

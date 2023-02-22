# S3
## Configuration
1. Aller sur la page AWS console
![image](https://user-images.githubusercontent.com/62069633/219879253-9ef3e84b-d2e4-47e4-8679-47fbca72a5fc.png)
2. Taper S3 dans la barre de recherche et accéder à la page correspondant
![image](https://user-images.githubusercontent.com/62069633/219879299-eaf0f585-2098-4de3-b032-06617f2e3433.png)
3. Créer un nouveau compartiment
![image](https://user-images.githubusercontent.com/62069633/219879320-49d9518d-ba23-486b-8805-6e66e3515148.png)
4. Donner un nom à votre compartiment (doit être unique mondialement) et choisissez une région.
![image](https://user-images.githubusercontent.com/62069633/219879474-b4916f09-cfd6-4399-87ea-1b9a917828bc.png)
5. Décochez "bloquer tous les accès publics" et cocher la case juste en dessous pour donner votre consentement.
![image](https://user-images.githubusercontent.com/62069633/219879591-1de6eb58-d55b-44bd-b2c6-a76073d09c68.png)
6. Créer le compartiment
![image](https://user-images.githubusercontent.com/62069633/219879523-ff653dc2-09fe-4c66-9fce-c9c75e1a14d4.png)
7. Cliquer sur votre nouveau compartiment
![image](https://user-images.githubusercontent.com/62069633/219879716-eba33943-9f6a-4dcc-a4ee-5f1aee253149.png)
8. Tout en bas de "Propriété" se trouve "Hébergement de site Web statique", cliquer sur modifier.
![image](https://user-images.githubusercontent.com/62069633/219880339-cf9e2728-a250-42a0-88d0-4c7ebf7debec.png)
9. Cliquer ensuite sur "activer" puis dans document d'index rentrer `index.html` avant de faire "Enregistrer les modifications"
![image](https://user-images.githubusercontent.com/62069633/219880476-c604fcdf-4e71-4a02-bf07-153edba95b84.png)
10. Dans "Autorisations" entrer la stratégie de compartiment suivante:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::laporteouvertvisetoise/*"
            ]
        }
    ]
}
```
![image](https://user-images.githubusercontent.com/62069633/219880574-f7b1ed64-cc94-4fa0-a748-de4dcf113398.png)
11. Dans "Modifier la liste de contrôle d'accès (ACL)" cochez la case lecture pour tout le monde.
![image](https://user-images.githubusercontent.com/62069633/220601395-00051f32-4fad-4418-b6b1-c9e18b78077f.png)

## Mise en place du CI/CD
1. Aller sur la page AWS console
![image](https://user-images.githubusercontent.com/62069633/219879253-9ef3e84b-d2e4-47e4-8679-47fbca72a5fc.png)
2. Taper IAM dans la barre de recherche et accéder à la page correspondant
![image](https://user-images.githubusercontent.com/62069633/219883413-32663f32-8479-4d2e-ba76-7075a3c07418.png)
3. Dans "utilisateurs" cliquer sur "ajouter des utilisateurs"
![image](https://user-images.githubusercontent.com/62069633/219883450-0b6dcf20-9147-4166-9949-a4089350b7b8.png)
4. Entrer un nom et cliquer sur suivant
![image](https://user-images.githubusercontent.com/62069633/219883602-9d446868-e692-4501-b94a-8cb14860a4e9.png)
5. Dans "attacher directement des politiques" rechercher "S3" et cocher "AmazonS3FullAccess" avant de faire suivant.
![image](https://user-images.githubusercontent.com/62069633/219883671-945674d4-6b51-4848-ae03-70165acc84b5.png)
6. Faite ensuite "Créer un utilisateur"

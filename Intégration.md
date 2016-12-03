Le projet pourra etre facilement intégrable, la faute qu'on a fait dans ce projet c'est qu'on a utilisé un autre serveur que celui proposé, donc pour pouvoir retravailler sur le serveur SXP suffira de remplacer les deux serveurs.

A changer:
/app/add.component.ts 
    Template: formulaire d'ajout d'un item, on peut le garder ou à changer carrément.
    La class: à l'adapter pour le serveur SXP.
/app/items.component.ts
    à Changer carrément.

c'est que c'est deux fichiers qui faut changer, le serveur faut l'enlever, donc faut enlever tous les répertoires : 
/app/XXX/
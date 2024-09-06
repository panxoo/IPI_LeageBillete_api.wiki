# Liste des request d'API

## Authentification:


### Login:
L'authentification de l'utilisateur

* URL: https://localhost:7192/api/authentification/login
* Type: POST
* Body: \
{\
&emsp;"UserName": "user nom",\
&emsp;"Password": "user password"\
}
* Response: \
{\
&emsp;"UserName": "user nom",\
&emsp;"email": "user email",\
&emsp;"token": "Token d'authentification",\
&emsp;"state": "statut d'authentification 'Authorized ou Unauthorized'"\
}




## Administration des événements:


### événements actifs: 
Liste des événements actifs

* URL: https://localhost:7192/api/BilletAdmin/leagesActives
* Type: GET
* Body: 
* Response: \
[{\
&emsp;"event_leageId": "id événement",\
&emsp;"name": "nom événement",\
&emsp;"location": "address événement",\
&emsp;"description": "description",\
&emsp;"createDate": "date de création de l'événement"\
  }]\

***

### événements détails: 
Liste des événements détails, nombre de billets disponibles et vendus

* URL: https://localhost:7192/api/BilletAdmin/eventDetailList
* Type: GET
* Body: 
* Response: \
[{\
&emsp;"event_leageId": "id événement",\
&emsp;"name": "nom événement",\
&emsp;"location": "address événement",\
&emsp;"createDate": "date de création de l'événement"\
&emsp;"event_Leage_Details_Jours": \
[{\
&emsp;&emsp;"date_event": "jour événement",\
&emsp;&emsp;"ticket_disponible": "ticket disponible par jour",\
&emsp;&emsp;"ticket_vendu": "ticket vendu par jour",\
}]
}]\

***


### Créer un événement: 
Créer un nouvel événement avec les jours de l'événement et le modèle de tarification.

* URL: https://localhost:7192/api/BilletAdmin/addEvent
* Type: POST
* Body:  \
{\
&emsp;"name": "nom événement",\
&emsp;"location": "address événement",\
&emsp;"Description": "description"\
&emsp;"Event_Days": \
[{\
&emsp;&emsp;"eventdate": "jour événement",\
&emsp;&emsp;"capacity_ticket": "capacité de l'événement",\
&emsp;&emsp;"area": "zone d'événement",\
}],\
&emsp;"Price_tickets": \
[{\
&emsp;&emsp;"Name": "nom modèle du tarificationt",\
&emsp;&emsp;"price_unit": "prix d'événement l'unité",\
&emsp;&emsp;"Quantite_ticket_min": "le nombre minimum de billets pour le prix, pour différencier le billet de groupe ou le billet à l'unité",\
&emsp;&emsp;"is_all_event": "le prix s'applique à toute la durée de l'événement",\
&emsp;&emsp;"prix_eleve": "prix élevé",\
}],\
}
* Response: boolean
# Étape 2 - Utilisation de PipeCommunicator
** **
> PipeCommunicator repose sur un système de serveur et de client pour échanger des données

### A- Instanciation de votre PipeCommunicator

On instancie notre ``communicator`` pour pouvoir l'utiliser après. 
```cs
PipeCommunicator communicator = new PipeCommunicator();
```

### B- Premier envoi

On utilise la fonction ``SendMessage(EventObject msg)``. On commence par créer notre ``EventObject`` avant de l'utiliser pour l'envoi.
```cs
PipeCommunicator.EventObject msg = new PipeCommunicator.EventObject() // Création du contenu du message
{
    plugin = "monPlugin", // Nom du plugin => Obligatoire pour que le message puisse s'envoyer
    method = "maMéthode", // Nom de la méthode (Ex: playerDeath, sendTextToPlayer...) => Obligatoire pour que le message puisse s'envoyer
    content = new List<(string Key, string Value)> // Contenu additionnel pour transmettre des données (facultatif)
    {
        ("maClé", "maValeur"),
        ("uneAutreClé", "maDeuxièmeValeur")
    }
};

communicator.SendMessage(msg); // Envoi du message
```

### C- Recevoir les messages

Lorsqu'un message est envoyé, tous les plugins utilisant PipeCommunicator peuvent le lire. Pour cela, il faut passer par l'évent ``OnMessageReceived`` : 
```cs
communicator.OnEventReceived += message =>
{
    // Code
};
```

Vous pouvez écrire le code que vous souhaitez ci-dessus en utilisant l'argument ``message``. Celui-ci correspond au message qui a été envoyé au point B.

### D- Utilisation conventionnelle 

Lors de la réception du message, il est recommandé de passer par une autre fonction qui prend le message comme argument. Exemple : 
```cs
communicator.OnMessageReceived += message => { MaFonction(message); };
void MaFonction(EventObject msg)
{
    // Code
}

Le nom du plugin, nom de la méthode et données lors de l'envoi d'un message sont écrite en Lower Camel Case. (une minuscule au début puis une majuscule à chaque nouveau mot, écrit directement après)

L'utilisation conventionnelle n'est pas obligatoire pour que le plugin fonctionne. En revanche, cela permet aux autres développeurs de plus facilement interagir avec votre code et ce sont de bonnes habitudes à prendre.
``` 


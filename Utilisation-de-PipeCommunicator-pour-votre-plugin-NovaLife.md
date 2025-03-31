# Étape 1 - Installation de la librairie dans votre projet (VS uniquement)
** **
### A- Faites un clic droit sur "Références" > "ajouter une référence" dans l'explorateur de solution _(à droite par défaut)_.

![image](https://github.com/user-attachments/assets/b8d98533-7e95-47fb-9c8c-980c9969abdf)

### B- Cliquez sur "parcourir" en bas à droite de la fenêtre

![image](https://github.com/user-attachments/assets/bc451729-8ec0-48cd-b098-c3c6af43cf05)

### C- Sélectionnez le fichier ``PipeCommunicator.dll`` téléchargé depuis la page "releases" de ce repo puis faites "ajouter"


# Étape 2 - Utilisation de PipeCommunicator
** **
> PipeCommunicator repose sur un système de serveur pour échanger des données / messages

### A- Instanciation de votre PipeCommunicator

On instancie notre ``communicator`` pour pouvoir l'utiliser après. 
```cs
PipeCommunicator communicator = new PipeCommunicator();
```

### B- Premier envoi

On utilise la fonction ``SendMessage(string msg)``
```cs
communicator.SendMessage("Hello depuis un client !");
```

### C- Recevoir les messages

Lorsqu'un message est envoyé, tous les plugins utilisant PipeCommunicator peuvent le lire. Pour cela, il faut passer par l'évent ``OnMessageReceived`` : 
```cs
communicator.OnMessageReceived += message =>
{
    // Code
};
```

Vous pouvez écrire le code que vous souhaitez ci-dessus en utilisant l'argument ``message``. Celui-ci correspond au message qui a été envoyé au point B.

### D- Utilisation conventionnelle 

Lors de la réception du message, il est recommandé de passer par une autre fonction qui prend le message comme argument. Exemple : 
```cs
communicator.OnMessageReceived += message => { MaFonction(message); };
void MaFonction(string msg)
{
    // Code
}
``` 


**Attributs** :
- Kangaroo
- Porthandler
- Packethandler
- Plusieurs AX12 (nommés explicitement)
- Capteurs ultrasons
- Écran LCD

- Position x,y : pas updatée en temps réel à chaque timestep, mais updatée à chaque fin de mouvement (forcée ou non)
- Orientation
- Mouvement_en_cours


**Méthodes** :
- moveForwardTo(x,y, velocity_drive) : 1 seul mouvement tout droit vers la position absolue (x,y). On suppose que le robot est correctement orienté !!
- turnTo(orientation, velocity_turn) : 1 seul mouvement angulaire vers l'orientation absolue _orientation_.

# Listes des composants
## Grand Robot
- Base roulante
- 2 ultrasons (SRF04 - Ultra-Sonic Ranger) : 2 câbles 0/5V pour tous les capteurs, 1 câble trigger qui peut être en commun (pour envoyer le signal sonore), et 1 câble de lecture par capteur (pour lire la réponse qques dizaines de ms plus tard)
- 5 AX12
- Moteur CC pour la pompe, commandé par un relai : sur 1 pin quelconque branché au Rpi
- Un module Xbee, relié via une liaison série (?)
- écran LCD
- Câble jack de démarrage, connecté sur un pin quelconque
- (éventuellement : 6 infrarouges : 2 câbles 0/5V pour tous les IR, puis 1 câble (on/off) pour chaque IR, pour lire le résultat)

## Petit Robot
- Base roulante
- 2 ultrasons
- 3 AX12
- Câble jack de démarrage, connecté sur un pin quelconque
- (éventuellement : 6 infrarouges : 2 câbles 0/5V pour tous les IR, puis 1 câble (on/off) pour chaque IR, pour lire le résultat)

## Câblage alimentation de puissance avec arrêt d'urgence
à faire
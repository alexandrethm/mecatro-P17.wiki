# Listes des composants
## Grand Robot
### Liaisons série
- Base roulante Kangaroo
- Un module Xbee, relié via une liaison série (?)
- écran LCD

### Pins GPIO
- Moteur CC pour la pompe, commandé par un relai (écriture)
- Moteur CC pour le barillet, commandé par un relai (écriture)
- Câble jack de démarrage (lecture)
- 2 ultrasons (SRF04 - Ultra-Sonic Ranger) : 2 câbles 0/5V pour tous les capteurs, 1 câble trigger qui peut être en commun (pour envoyer le signal sonore), et 1 câble de lecture par capteur (pour lire la réponse qques dizaines de ms plus tard)
- (éventuellement : 6 infrarouges : 2 câbles 0/5V pour tous les IR, puis 1 câble (on/off) pour chaque IR, pour lire le résultat)

### Autres liaisons
- Un port USB USB2AX, pour commander les 5 AX-12
- encodeur ??

## Petit Robot
### Liaisons série
- Base roulante Kangaroo

### Pins GPIO
- Câble jack de démarrage (lecture)
- 2 ultrasons (idem grand robot)

### Autres liaisons
- Un port USB USB2AX, pour commander 4 AX-12
- 2 ultrasons
- (éventuellement : 6 infrarouges : 2 câbles 0/5V pour tous les IR, puis 1 câble (on/off) pour chaque IR, pour lire le résultat)
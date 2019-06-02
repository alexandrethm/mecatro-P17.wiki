# Listes des composants

## Grand Robot
### Liaisons série
Via les ports TX/RX, soit en utilisant un adaptateur USB/TTL, soit directement sur les pins du RPi.
- Base roulante Kangaroo
- Un module Xbee
- écran LCD

### Pins GPIO
- Moteur CC pour la pompe, commandé par un relai (écriture)
- Moteur CC pour le barillet, commandé par un relai (écriture)
- Encodeur pour connaître la position du barillet (2 pins en lecture)
- Câble jack de démarrage (lecture)
- 2 ultrasons (SRF04 - Ultra-Sonic Ranger) : 2 câbles 0/5V pour tous les capteurs, 1 câble trigger qui peut être en commun (pour envoyer le signal sonore), et 1 câble de lecture par capteur (pour lire la réponse qques dizaines de ms plus tard)
- (non utilisés : 6 infrarouges, 2 câbles 0/5V pour tous les IR, puis 1 câble (on/off) pour chaque IR, pour lire le résultat)

### Autres liaisons
- Un port USB USB2AX, pour commander les 5 AX-12

## Petit Robot
### Liaisons série
- Base roulante Kangaroo

### Pins GPIO
- Câble jack de démarrage (lecture)
- 2 ultrasons (idem grand robot)
- (non utilisés : 6 infrarouges, 2 câbles 0/5V pour tous les IR, puis 1 câble (on/off) pour chaque IR, pour lire le résultat)

### Autres liaisons
- Un port USB USB2AX, pour commander 4 AX-12
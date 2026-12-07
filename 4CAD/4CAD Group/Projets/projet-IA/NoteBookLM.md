
### **1. Robotique – KUKA LBR iiwa 7 R800**

1. **Question :** Quelle est la charge nominale et la portée maximale du robot cobot KUKA LBR iiwa 7 R800 ? **Réponse :** La charge nominale du KUKA LBR iiwa 7 R800 est de **7 kg** et sa portée maximale est de **800 mm**.
    
2. **Question :** Quelle est la répétabilité de position (selon la norme ISO 9283) du robot KUKA LBR iiwa 7 R800 ? **Réponse :** La répétabilité de position du LBR iiwa 7 R800 est de **± 0,1 mm**.
    
3. **Question :** Quel est le poids approximatif du robot KUKA LBR iiwa 7 R800 ainsi que son indice de protection général ? **Réponse :** Le robot pèse environ **23,9 kg** et dispose d'un indice de protection **IP54** (y compris pour le poignet en ligne).
    
4. **Question :** Quelle est l'amplitude maximale de mouvement (plage de déplacement) autorisée pour l'axe 7 du KUKA LBR iiwa ? **Réponse :** L'axe 7 du robot dispose d'une plage de mouvement de **±175 °**.
    
5. **Question :** Quel est le nom du contrôleur KUKA associé au robot LBR iiwa pour simplifier sa mise en service ? **Réponse :** Il s'agit du contrôleur **KUKA Sunrise Cabinet**.
    

---

### **2. Vision industrielle – Datalogic Matrix 300N**

6. **Question :** Quel type de capteur d'image et quelle résolution exacte intègre le lecteur de code-barres Datalogic Matrix 300N ? **Réponse :** Le Matrix 300N est équipé d'un capteur **CMOS avec Global Shutter** offrant une résolution de **1,3 Mpixels SXGA (1280 x 1024 pixels)**.
    
7. **Question :** Quelle est la fréquence d'acquisition d'images (_frame rate_) maximale du Datalogic Matrix 300N ? **Réponse :** La fréquence d'acquisition est de **60 images par seconde (frames/sec)**.
    
8. **Question :** Quelles sont les dimensions physiques et l'indice de protection du Matrix 300N avec les connecteurs placés à 0° ? **Réponse :** Ses dimensions sont de **95 x 54 x 43 mm** (pour un poids d'environ **238 g**) avec une classe de protection **IP67**.
    
9. **Question :** Quelle restriction spécifique s'applique au mode d'alimentation Power over Ethernet (PoE) sur les modèles Matrix 300N PoE ? **Réponse :** Les modèles Matrix 300N PoE acceptent uniquement la configuration **Alternative A** (alimentation sur les broches RJ45 1, 2, 3 et 6, Classe 0). La configuration Alternative B (broches 4, 5, 7 et 8) n'est **pas supportée**.
    

---

### **3. Communication industrielle – Passerelle ProSoft PLX31-EIP-MBS**

10. **Question :** Quelle est la plage de tension d'alimentation tolérée et la température de fonctionnement de la passerelle ProSoft PLX31 ? **Réponse :** La tension nominale est de **24 VDC** (plage autorisée de **10 à 36 VDC**) et sa température de fonctionnement s'étend de **-25 °C à 70 °C** (-13 °F à 158 °F).
    
11. **Question :** Combien de connexions serveur de Classe 3 EtherNet/IP la passerelle ProSoft PLX31 prend-elle en charge ? **Réponse :** Elle prend en charge jusqu'à **5 connexions serveur de Classe 3**.
    
12. **Question :** Quelle est la résistance aux chocs mécaniques en fonctionnement du module ProSoft PLX31 selon la norme IEC 60068-2-27 ? **Réponse :** La résistance aux chocs en fonctionnement est de **15G pendant 11 ms sur 3 axes**.
    

---

### **4. Impression industrielle – SATO CL4NX / CL6NX**

13. **Question :** Quelle est la plage de vitesse d'impression réglable pour une imprimante SATO CL4NX avec une tête d'impression de 203 dpi ? **Réponse :** Pour une résolution de 203 dpi, la vitesse réglable varie de **2 à 10 ips** (_inches per second_).
    
14. **Question :** Comment réagit le réglage de vitesse d'impression de la SATO CL4NX si un kit _linerless_ optionnel est installé ? **Réponse :** La plage de vitesse est bridée entre **2 et 6 ips** quelle que soit la résolution. Si la vitesse était réglée à 7 ips ou plus, elle bascule automatiquement à **4 ips** après l'installation du kit.
    
15. **Question :** Quelle consigne d'avertissement (_CAUTION_) doit être appliquée avant de modifier les réglages dans le menu Interface d'une imprimante SATO CL4NX/CL6NX ? **Réponse :** Il ne faut **jamais modifier les réglages du menu Interface s'il reste des travaux d'impression en mémoire** ; il convient d'exécuter ou d'annuler les travaux au préalable.
    

---

### **5. Systèmes de vissage & Protocoles – Desoutter / Open Protocol**

16. **Question :** Dans le protocole Desoutter, quelle est la fonction de la commande MID 7402 envoyée par l'intégrateur vers un contrôleur CVIxII ? **Réponse :** La commande **MID 7402** permet de **s'abonner aux résultats de vissage** (_Cycle & phases results subscribe_). Le contrôleur transmet ensuite les télégrammes de résultats de phases (MID 7404) et de cycles (MID 7406) après chaque vissage.
    
17. **Question :** Quel télégramme et quel code d'erreur sont renvoyés par un contrôleur Desoutter si l'on envoie la commande de désabonnement MID 7403 alors qu'aucun abonnement n'existe ? **Réponse :** Le contrôleur répond avec une erreur **MID 0004 associée au code d'erreur 72** (_"Subscription does not exist"_).
    
18. **Question :** Dans la spécification Open Protocol (Release 1.6), de combien d'octets se compose l'en-tête (_header_) standard d'un message et quelle est la taille du champ de longueur ? **Réponse :** L'en-tête comprend exactement **20 octets ASCII**, dont les **4 premiers octets** (octets 1 à 4) codent la longueur totale du message (de 0000 à 9999).
    
19. **Question :** Quelle est la consommation électrique en veille (_standby_) d'un coffret de vissage Desoutter CVI3 ? **Réponse :** La consommation électrique en veille est de **17 W**.
    

---

### **6. Automatisme – Contrôleur WAGO PFC200 (Série 750-8212)**

20. **Question :** Quelle est la plage de température ambiante d'utilisation pour les modèles WAGO PFC200 équipés de la plage de température étendue (références 750-xxx/025-xxx) ? **Réponse :** Pour ces composants à plage étendue, la température ambiante de fonctionnement s'étend de **−20 °C à +60 °C**.

---

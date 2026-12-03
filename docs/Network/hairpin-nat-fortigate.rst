=====================================
Hairpin NAT – FortiGate
=====================================


Présentation
============

Le *hairpin NAT* (ou NAT loopback) permet à un poste interne de joindre un serveur interne
**via son IP publique** (celle de la VIP), par exemple quand le DNS renvoie l'adresse publique
à tout le monde.

Cas traité ici : un serveur publié sur Internet par une VIP dans un VLAN (``VLAN_SRV``), et des
postes d'un autre VLAN (``VLAN_USERS``) qui doivent l'atteindre par l'IP publique.


Schéma fonctionnel
------------------

.. code-block:: text

                         Internet
                            │
                     ┌──────┴──────┐  wan1 : 203.0.113.1
                     │  FortiGate  │  VIP  : 203.0.113.10 → 192.168.30.10
                     └──┬───────┬──┘
           VLAN_USERS   │       │   VLAN_SRV
         192.168.20.0/24│       │192.168.30.0/24
                        │       │
                    ┌───┴──┐ ┌──┴─────┐
                    │ Poste│ │ Serveur│
                    └──────┘ └────────┘

   Poste 192.168.20.50 ──► 203.0.113.10 (IP publique) ──► DNAT ──► 192.168.30.10


Ancienne méthode : règle dédiée VLAN → VLAN
===========================================

Méthode historique (cookbook FortiOS 5.4) : une règle spécifique entre les VLAN internes avec
la VIP en destination, en plus de la règle WAN → VLAN.

- VIP avec l'interface externe sur ``any`` (sinon elle n'est pas sélectionnable dans une règle
  dont l'interface d'entrée n'est pas le WAN) ;
- règle ``VLAN_USERS → VLAN_SRV`` avec la VIP en destination.

Inconvénients : une règle de plus par VIP et par VLAN source, et une VIP qui ne peut plus être
liée au WAN.

.. code-block:: text

   config firewall policy
       edit 0
           set name "USERS_to_SRV_hairpin"
           set srcintf "VLAN_USERS"
           set dstintf "VLAN_SRV"
           set srcaddr "NET_VLAN_USERS"
           set dstaddr "VIP_SRV_WEB"
           set action accept
           set schedule "always"
           set service "HTTPS"
       next
   end


Méthode actuelle : réutiliser la règle WAN → VLAN (VIP)
=======================================================

Plus besoin de règle dédiée : il suffit d'ajouter le **subnet de l'autre VLAN en source** de la
règle existante qui publie la VIP (``wan1 → VLAN_SRV``).

Fonctionnement
--------------

1. Le poste envoie le paquet vers ``203.0.113.10``. La route vers cette IP part par ``wan1`` :
   la règle d'accès Internet existante ``VLAN_USERS → wan1`` est trouvée.
2. Le FortiGate reconnaît la VIP, fait le DNAT vers ``192.168.30.10`` et évalue la règle
   ``wan1 → VLAN_SRV`` qui porte la VIP.
3. À ce stade la source est **toujours l'IP d'origine du poste** (``192.168.20.50``), pas une IP
   publique : si la règle WAN → VLAN filtre la source (adresses publiques autorisées, objet
   Geo-IP…), le poste ne correspond pas et le trafic tombe sur l'implicit deny (``policy 0``).

D'où la seule modification : ajouter ``NET_VLAN_USERS`` en source de cette règle.
Le trafic passe par deux règles mais crée **une seule session**, et seule la règle VIP apparaît
dans les logs.

Configuration
-------------

Objet adresse du VLAN utilisateurs (sans interface associée, puisqu'il est utilisé dans une règle
dont l'entrée est ``wan1``) :

.. code-block:: text

   config firewall address
       edit "NET_VLAN_USERS"
           set subnet 192.168.20.0 255.255.255.0
       next
   end

VIP liée au WAN :

.. code-block:: text

   config firewall vip
       edit "VIP_SRV_WEB"
           set extip 203.0.113.10
           set extintf "wan1"
           set mappedip "192.168.30.10"
           set portforward enable
           set extport 443
           set mappedport 443
       next
   end

Règle existante WAN → VLAN : on ajoute simplement le subnet interne en source.

.. code-block:: text

   config firewall policy
       edit 10
           set name "WAN_to_SRV_VIP"
           set srcintf "wan1"
           set dstintf "VLAN_SRV"
           set srcaddr "IP_PUBLIQUES_AUTORISEES" "NET_VLAN_USERS"
           set dstaddr "VIP_SRV_WEB"
           set action accept
           set schedule "always"
           set service "HTTPS"
       next
   end

.. tip::

    Pour ajouter une source sans retaper la liste complète : ``append srcaddr "NET_VLAN_USERS"``.

.. note::

    Si la règle a déjà ``srcaddr "all"``, il n'y a **rien à modifier** : le hairpin fonctionne
    dès que la règle Internet ``VLAN_USERS → wan1`` existe.


Conditions
==========

.. list-table:: Prérequis pour que le hairpin passe par la règle VIP
   :widths: 30 70
   :header-rows: 1

   * - Élément
     - Détail
   * - Règle VLAN → WAN
     - Une règle ``VLAN_USERS → wan1`` doit autoriser la destination (IP publique ou ``all``)
       et le service. Sans elle, le trafic est bloqué. La règle Internet classique
       (``all`` / ``ALL``, NAT activé) suffit.
   * - Source de la règle VIP
     - Le subnet du VLAN client (ou ``all``) doit être en source de la règle WAN → VLAN.
   * - ``srcintf-filter`` de la VIP
     - S'il est défini, il doit contenir l'interface du VLAN client (ou ``wan1`` selon le cas),
       sinon la VIP n'est pas appliquée.
   * - Central NAT
     - Méthode décrite pour le mode NAT classique (VIP référencée dans la règle).
       En Central NAT, la VIP n'est pas dans la règle : utiliser un objet adresse de l'IP mappée.
   * - Policy route
     - Une *policy route* qui force le VLAN client vers le WAN peut casser le hairpin :
       ajouter avant une policy route ``dst 192.168.30.10`` en ``action deny`` (= retour au routage normal).
   * - Serveur dans le même VLAN que le client
     - Activer le NAT source sur la règle pour éviter un routage asymétrique (le serveur
       répondrait directement au poste).


IP source vue par le serveur
----------------------------

- **NAT désactivé** sur la règle WAN → VLAN : le serveur voit l'IP réelle du poste
  (``192.168.20.50``). Le retour passe par le FortiGate puisque les VLAN sont différents.
- **NAT activé** sur la règle WAN → VLAN : le serveur voit l'IP de l'interface ``VLAN_SRV``
  (ou celle de l'IP pool). Le NAT de la règle VLAN → WAN n'est **pas** appliqué.

.. warning::

    Activer le NAT sur la règle WAN → VLAN s'applique aussi aux clients Internet : le serveur
    ne verra plus les vraies IP publiques. Si c'est gênant, dupliquer la règle avec uniquement
    ``NET_VLAN_USERS`` en source et le NAT activé, placée au-dessus.


Version FortiOS
===============

.. list-table:: Ce qui est vérifié et ce qui est inféré
   :widths: 20 80
   :header-rows: 1

   * - Statut
     - Détail
   * - ✅ Vérifié
     - Comportement « deux règles, une seule session » (VLAN → WAN puis WAN → VLAN avec VIP)
       décrit par Fortinet dans *Technical Tip: Configuring Hairpin NAT (VIP)*, exemple 4.
   * - ✅ Vérifié
     - Ajout du subnet LAN en source de la règle WAN → serveur (VIP) donné comme solution par
       Fortinet : *Hairpin NAT VIP with Geo IP object configured in policy source blocks the access
       from LAN users* (2022) et *Restrict a hairpin NAT to a specific interface* (2024).
   * - ✅ Vérifié
     - Testé par un tiers en **FortiOS 7.2.8** (samuraj-cz.com, 2026).
   * - ⚠️ Non trouvé
     - Aucune doc officielle Fortinet n'indique une version **à partir de laquelle** ce comportement
       s'applique, ni de changement documenté dans les release notes.
   * - 🔎 Inféré
     - Probablement valable en 7.4, 7.6 et 8.0 : les articles Fortinet ci-dessus sont maintenus
       (mise à jour 2026) sans mention de changement. À confirmer par un ``debug flow`` sur le
       boîtier. La méthode à règle dédiée (cookbook 5.4 / handbook 6.0) reste valable, simplement
       plus nécessaire.

.. note::

    ``match-vip`` ne concerne que les règles **deny** : il permet à une règle deny de bloquer du
    trafic destiné à une VIP. Depuis FortiOS 7.2.4 il est activé par défaut sur les nouvelles
    règles deny (bug 819937). Une règle deny ``VLAN_USERS → wan1`` placée avant la règle Internet
    peut donc bloquer le hairpin.


Vérification
============

.. code-block:: text

   diagnose debug reset
   diagnose debug flow filter saddr 192.168.20.50
   diagnose debug flow filter daddr 203.0.113.10
   diagnose debug flow show function-name enable
   diagnose debug flow show iprope enable
   diagnose debug console timestamp enable
   diagnose debug flow trace start 20
   diagnose debug enable

Résultat attendu : ``DNAT 203.0.113.10->192.168.30.10`` puis ``Allowed by Policy-10``.

Arrêt :

.. code-block:: text

   diagnose debug disable
   diagnose debug flow trace stop

.. list-table:: Problèmes courants et résolutions
   :widths: 40 60
   :header-rows: 1

   * - Symptôme
     - Résolution
   * - ``Denied by forward policy check (policy 0)``
     - Le subnet du VLAN client manque en source de la règle VIP, ou la règle VLAN → WAN n'existe pas.
   * - Pas de ``DNAT`` dans le debug
     - ``srcintf-filter`` / ``src-filter`` de la VIP excluent le poste, ou une VIP placée avant masque celle-ci.
   * - Le trafic part sur Internet
     - Policy route vers le WAN : ajouter une policy route ``deny`` pour l'IP du serveur.


Sources
=======

- `Fortinet – Technical Tip: Configuring Hairpin NAT (VIP) <https://community.fortinet.com/fortigate-3/technical-tip-configuring-hairpin-nat-vip-97324>`_
- `Fortinet – Hairpin NAT VIP with Geo IP object in policy source blocks LAN users <https://community.fortinet.com/fortigate-3/technical-tip-hairpin-nat-vip-with-geo-ip-object-configured-in-policy-source-blocks-the-access-from-lan-users-110696>`_
- `Fortinet – Restrict a hairpin NAT to a specific interface <https://community.fortinet.com/t5/FortiGate/Technical-Tip-Restrict-a-hairpin-NAT-to-a-specific-interface/ta-p/332309>`_
- `Fortinet – Admin Guide 8.0 : Hairpin NAT <https://docs.fortinet.com/document/fortigate/8.0.3/administration-guide/736522/hairpin-nat>`_
- `Fortinet – Cookbook 5.4 : Hair-pinning <https://docs.fortinet.com/document/fortigate/5.4.0/cookbook/856642>`_
- `Samuraj – FortiGate Hairpin NAT, SNAT and DNAT behavior between networks <https://www.samuraj-cz.com/en/article/fortigate-hairpin-nat-snat-and-dnat-behavior-between-networks/>`_

=====================================================
Compte de service d'envoi de mails (Entra ID / EXO)
=====================================================


Présentation
============

Pour un compte de service qui envoie des e-mails, la méthode recommandée n'utilise **pas** de compte
utilisateur avec mot de passe. On combine :

- une **application Entra ID** (un principal de service) ;
- une **boîte partagée** comme expéditeur ;
- l'API **Microsoft Graph** ``sendMail``, avec le droit ``Mail.Send`` limité à cette seule boîte par le
  **RBAC for Applications** d'Exchange Online.

.. list-table:: Récapitulatif
   :widths: 40 60
   :header-rows: 1

   * - Cas
     - Solution
   * - Nouvelle application ou script
     - Graph ``Mail.Send`` + RBAC for Applications
   * - L'application ne fait que du SMTP mais gère OAuth
     - SMTP AUTH OAuth (``SMTP.SendAsApp``)
   * - Équipement sans OAuth (copieur, ERP ancien)
     - Connecteur de relais, ou service tiers / Azure Communication Services Email
   * - Compte utilisateur + mot de passe SMTP
     - **À abandonner** (Basic auth désactivée par défaut fin décembre 2026)


Pourquoi ne pas utiliser un login / mot de passe en SMTP
=========================================================

Calendrier actuel de Microsoft pour l'authentification **Basic** en **SMTP AUTH** (annonce de janvier 2026,
message center MC786329) :

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Échéance
     - Changement
   * - Jusqu'à décembre 2026
     - Aucun changement.
   * - Fin décembre 2026
     - Basic auth SMTP AUTH **désactivée par défaut** pour tous les tenants existants. Les admins peuvent
       encore la **réactiver** si besoin. Les tenants créés après cette date ne l'ont pas par défaut : OAuth
       est la méthode supportée.
   * - Second semestre 2027
     - Microsoft annoncera la date de **suppression définitive**.

.. warning::

    Ne rien construire de nouveau sur SMTP AUTH avec login / mot de passe.

.. note::

    - `Updated Exchange Online SMTP AUTH Basic Authentication Deprecation Timeline (Exchange Team Blog) <https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835>`_
    - `Deprecation of Basic authentication in Exchange Online <https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online>`_


Méthode recommandée : application Entra ID + Graph + RBAC Exchange
===================================================================

1. Créer la boîte expéditrice
-----------------------------

Créer une **boîte partagée**, par exemple ``noreply@contoso.com``. Elle ne demande pas de licence
(tant qu'elle reste sous 50 Go) et personne ne s'y connecte.

.. note::

    `Shared mailboxes in Exchange Online <https://learn.microsoft.com/en-us/exchange/collaboration-exo/shared-mailboxes>`_


2. Créer l'application dans Entra ID
------------------------------------

- *Entra ID > App registrations > New registration*.
- Ajouter un **certificat** (préférable) ou un **secret client** (*Certificates & secrets*).
- Noter :

  - l'**Application (client) ID** ;
  - l'**Object ID du principal de service**.

.. important::

    L'Object ID à utiliser se trouve dans **Enterprise applications**, pas dans **App registrations**.
    Avec le mauvais Object ID, l'authentification échoue.

.. note::

    `Register an application in Microsoft Entra ID <https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app>`_


3. Ne pas accorder Mail.Send dans Entra
---------------------------------------

Si on donne le consentement admin à ``Mail.Send`` (Application) dans Entra, l'application peut envoyer
**au nom de n'importe quel utilisateur du tenant**. On donne plutôt le droit **côté Exchange**, avec une
portée limitée : le RBAC for Applications associe l'autorisation à une étendue de ressources qui précise
les boîtes accessibles à l'application.

.. warning::

    Les droits Entra et les droits RBAC Exchange **s'additionnent**. Si ``Mail.Send`` est consenti dans Entra,
    la restriction RBAC n'a aucun effet : retirer le consentement Entra.

.. tip::

    Le RBAC for Applications **remplace les Application Access Policies**
    (``New-ApplicationAccessPolicy``).

.. note::

    `Role Based Access Control for Applications in Exchange Online <https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac>`_


4. Configurer Exchange Online (PowerShell)
------------------------------------------

.. code-block:: powershell

    Connect-ExchangeOnline

    # Déclarer le principal de service dans Exchange
    New-ServicePrincipal -AppId "<AppId>" -ObjectId "<ObjectId_SP>" -DisplayName "SVC-Mailer"

    # Étendue limitée à la boîte expéditrice
    New-ManagementScope -Name "Scope-NoReply" `
      -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'noreply@contoso.com'"

    # Donner Mail.Send uniquement sur cette étendue
    New-ManagementRoleAssignment -App "<AppId>" -Role "Application Mail.Send" `
      -CustomResourceScope "Scope-NoReply"

    # Vérifier (InScope = True pour noreply, False pour une autre boîte)
    Test-ServicePrincipalAuthorization -Identity "<AppId>" -Resource "noreply@contoso.com" | Format-Table

.. important::

    - Rôle nécessaire : **Exchange Administrator** dans Entra ID (ou groupe *Organization Management* dans Exchange).
    - Propagation : **30 minutes à 2 heures** (cache). ``Test-ServicePrincipalAuthorization`` contourne ce cache :
      il peut renvoyer ``True`` alors que l'envoi est encore refusé.

.. note::

    - `Test-ServicePrincipalAuthorization <https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/test-serviceprincipalauthorization>`_
    - `Role Based Access Control for Applications in Exchange Online <https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac>`_


5. Envoyer un message
---------------------

L'application obtient un jeton en **client credentials** avec la portée ``https://graph.microsoft.com/.default``,
puis appelle :

.. code-block:: http

    POST https://graph.microsoft.com/v1.0/users/noreply@contoso.com/sendMail HTTP/1.1
    Content-Type: application/json

    {
      "message": {
        "subject": "Test",
        "body": { "contentType": "Text", "content": "Bonjour" },
        "toRecipients": [ { "emailAddress": { "address": "dest@exemple.com" } } ]
      },
      "saveToSentItems": false
    }

Réponse attendue : ``202 Accepted`` (corps vide). ``saveToSentItems`` vaut ``true`` par défaut.

.. note::

    - `user: sendMail (Microsoft Graph) <https://learn.microsoft.com/en-us/graph/api/user-sendmail>`_
    - `OAuth 2.0 client credentials flow <https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow>`_


Si l'application ne sait faire que du SMTP
==========================================

SMTP AUTH avec OAuth (app-only)
-------------------------------

1. Dans l'application, ajouter la permission **SMTP.SendAsApp** (*API permissions > APIs my organization uses >
   Office 365 Exchange Online > Application permissions*) et donner le **consentement admin**.
2. Déclarer le principal de service dans Exchange (``New-ServicePrincipal``, comme plus haut).
3. Donner l'accès à la boîte :

   .. code-block:: powershell

       Add-MailboxPermission -Identity noreply@contoso.com -User <ObjectId_SP> -AccessRights FullAccess

4. Activer SMTP AUTH sur la boîte :

   .. code-block:: powershell

       Set-CASMailbox noreply@contoso.com -SmtpClientAuthenticationDisabled $false

5. Demander le jeton avec la portée ``https://outlook.office365.com/.default``, puis s'authentifier en
   ``XOAUTH2`` sur ``smtp.office365.com:587`` (STARTTLS, TLS 1.2 minimum).

.. note::

    - `Authenticate an IMAP, POP or SMTP connection using OAuth <https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth>`_
    - `Enable or disable SMTP AUTH in Exchange Online <https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission>`_


Appareil ou application ancienne sans OAuth (copieur, ERP ancien)
-----------------------------------------------------------------

- **Relais SMTP via un connecteur entrant** Exchange Online : IP publique fixe (non partagée) ou certificat,
  port 25 vers le MX du domaine (``contoso-com.mail.protection.outlook.com``).
- **Service tiers** ou **Azure Communication Services Email**, qui convient aussi aux gros volumes
  (destinataires internes et externes).

.. note::

    - `How to set up a multifunction device or application to send email using Microsoft 365 <https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365>`_
    - `Overview of Azure Communication Services email <https://learn.microsoft.com/en-us/azure/communication-services/concepts/email/email-overview>`_
    - `Email SMTP support in Azure Communication Services <https://learn.microsoft.com/en-us/azure/communication-services/concepts/email/email-smtp-overview>`_


Tester depuis son PC
====================

Script PowerShell (5.1 ou 7), sans module à installer : il demande un jeton à Entra ID, puis appelle Graph.
Pour ce test, on utilise le **secret client** de l'application.

1. Script de test
-----------------

Remplacer les premières valeurs, puis coller le tout dans une console PowerShell :

.. code-block:: powershell

    $tenantId = "<Tenant ID>"           # Entra ID > Vue d'ensemble
    $clientId = "<Application (client) ID>"
    $from     = "noreply@contoso.com"   # la boîte autorisée par le RBAC
    $to       = "vous@contoso.com"

    # Saisie du secret sans l'écrire dans le script (nom d'utilisateur = client ID)
    $cred   = Get-Credential -UserName $clientId -Message "Collez le secret client"
    $secret = $cred.GetNetworkCredential().Password

    # 1) Obtenir un jeton (client credentials)
    $token = (Invoke-RestMethod -Method Post `
      -Uri "https://login.microsoftonline.com/$tenantId/oauth2/v2.0/token" `
      -Body @{
        client_id     = $clientId
        client_secret = $secret
        scope         = "https://graph.microsoft.com/.default"
        grant_type    = "client_credentials"
      }).access_token

    # 2) Envoyer le mail
    $mail = @{
      message = @{
        subject      = "Test compte de service"
        body         = @{ contentType = "Text"; content = "Envoi de test via Graph, réussi." }
        toRecipients = @(@{ emailAddress = @{ address = $to } })
      }
      saveToSentItems = $true
    } | ConvertTo-Json -Depth 10

    Invoke-RestMethod -Method Post `
      -Uri "https://graph.microsoft.com/v1.0/users/$from/sendMail" `
      -Headers @{ Authorization = "Bearer $token" } `
      -ContentType "application/json; charset=utf-8" `
      -Body ([Text.Encoding]::UTF8.GetBytes($mail))

    "Envoyé (pas de réponse = succès, HTTP 202)"

Si la commande ne renvoie aucune erreur, l'envoi a réussi. Vérifier la réception, ainsi que le dossier
**Éléments envoyés** de la boîte ``noreply``.


2. Vérifier que la restriction fonctionne
-----------------------------------------

Relancer uniquement le dernier ``Invoke-RestMethod`` avec une **autre boîte** du tenant dans ``$from``.
Résultat attendu : erreur ``403`` / ``ErrorAccessDenied``.

.. warning::

    Si cet envoi passe, l'application a un droit ``Mail.Send`` trop large : vérifier qu'aucun consentement admin
    n'a été donné à ``Mail.Send`` dans Entra.

.. tip::

    En collant le jeton dans https://jwt.ms, la déclaration ``roles`` ne contient **pas** ``Mail.Send`` : c'est
    normal, le droit est accordé côté Exchange et non dans Entra.


3. Erreurs fréquentes
---------------------

.. list-table::
   :widths: 40 60
   :header-rows: 1

   * - Erreur
     - Cause probable
   * - ``AADSTS7000215`` (invalid client secret)
     - L'**ID** du secret a été copié au lieu de sa **valeur**, ou le secret a expiré.
   * - ``AADSTS700016``
     - Mauvais client ID ou mauvais tenant ID.
   * - ``403 ErrorAccessDenied`` sur la bonne boîte
     - RBAC pas encore propagé (attendre 30 min à 2 h) ou étendue mal définie. Vérifier avec
       ``Test-ServicePrincipalAuthorization``.
   * - ``404 ErrorInvalidUser`` / ``MailboxNotEnabledForRESTAPI``
     - Adresse ``$from`` erronée, ou boîte pas encore provisionnée.

.. note::

    `Microsoft Entra authentication and authorization error codes <https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes>`_


4. Variante avec certificat (plus proche de la production)
----------------------------------------------------------

Si l'application utilise un certificat installé dans ``Cert:\CurrentUser\My``, passer par le module
Microsoft Graph (PowerShell 7 pour ``-AsHashtable``) :

.. code-block:: powershell

    Install-Module Microsoft.Graph.Users.Actions -Scope CurrentUser
    Connect-MgGraph -TenantId $tenantId -ClientId $clientId -CertificateThumbprint "<empreinte>"
    Send-MgUserMail -UserId $from -BodyParameter ($mail | ConvertFrom-Json -AsHashtable)

.. important::

    Une fois le test terminé, **supprimer le secret** dans Entra s'il ne servait qu'à cet essai.

.. note::

    - `Use app-only authentication with the Microsoft Graph PowerShell SDK <https://learn.microsoft.com/en-us/powershell/microsoftgraph/app-only>`_
    - `Send-MgUserMail <https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users.actions/send-mgusermail>`_


Sources
=======

- `Microsoft – Role Based Access Control for Applications in Exchange Online <https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac>`_
- `Microsoft – Updated Exchange Online SMTP AUTH Basic Authentication Deprecation Timeline <https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835>`_
- `Microsoft – Deprecation of Basic authentication in Exchange Online <https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online>`_
- `Microsoft – user: sendMail (Graph) <https://learn.microsoft.com/en-us/graph/api/user-sendmail>`_
- `Microsoft – OAuth 2.0 client credentials flow <https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow>`_
- `Microsoft – Authenticate an IMAP, POP or SMTP connection using OAuth (SMTP.SendAsApp) <https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth>`_
- `Microsoft – Enable or disable SMTP AUTH in Exchange Online <https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission>`_
- `Microsoft – Set up a multifunction device or application to send email (relais / connecteur) <https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365>`_
- `Microsoft – Overview of Azure Communication Services email <https://learn.microsoft.com/en-us/azure/communication-services/concepts/email/email-overview>`_
- `Microsoft – Use app-only authentication with the Microsoft Graph PowerShell SDK <https://learn.microsoft.com/en-us/powershell/microsoftgraph/app-only>`_
- `Message center MC786329 (copie merill.net) <https://mc.merill.net/message/MC786329>`_
- `heise – Exchange Online: Microsoft updates timeline for SMTP Auth Basic end <https://heise.de/-11156432>`_

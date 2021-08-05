# Welcome to he Monujo wiki, a Lokavaluto project!

You will find here all the documentation you need about the development of Monujo, the Lokavaluto payment application.

- [Development priorities](#dev-priorities)
- [Project organisation](#project-organisation)
  * [Team](#team)
    + [Project management](#project-management)
    + [Design](#design)
    + [Development team](#development-team)
  * [Communication tools](#communication-tools)
  * [General documentation](#general-documentation)
- [Development resources](#development-resources)
  * [Mobile App development:](#mobile-app-development-)
  * [Web App development](#web-app-development)
  * [Odoo specific:](#odoo-specific-)
  * [Cyclos specific](#cyclos-specific)
  * [Biletujo specific](#biletujo-specific)

***

# Development Priorities

1. Créditer son compte (Mobile & Web)
2. Possibilité de se déconnecter (Mobile & Web)
3. Réaliser un paiement en trouvant le destinataire en scannant un QR code (Mobile)
4. Consulter les fiches professionnels depuis la cartographie (Mobile)
5. Rajouter des contacts en favoris :
- depuis la fiche profil (Mobile)
- après la réalisation d'un paiement à ce contact (Mobile & Web)
6. Afficher l'historique des transactions (Mobile & Web)
7. Afficher le détail d'une transaction (Mobile & Web)
8. Effectuer un paiement à un contact depuis sa fiche profile (Mobile)
9. Désactiver son compte (attention, ce n'est pas une suppression) (Mobile & Web)

***

# Project organisation

## Team

### Project management

* **Product Owner :** [Aurélien Bisotti](https://www.linkedin.com/in/aurelienbisotti/), [Mathieu Sarrasin](https://github.com/MatSarr)
* **Scrum Master :** [Stéphan Sainléger](https://github.com/stephansainleger)

### Design

* **App designer :** [Ivan Mancel](https://www.linkedin.com/in/ivan-mancel-b9357683)

### Development team

* **Dev mobile app :** [Martin Guillon](https://github.com/orgs/Lokavaluto/people/farfromrefug)
* **Dev web app :** [Alexandre Brayer](https://github.com/AlexandreBrayer), [Gaspard Lonchampt](https://github.com/gaspard-lonchampt)
* **Dev Odoo :** [Nicolas Jeudy](https://github.com/njeudy), [Stéphan Sainléger](https://github.com/stephansainleger)
* **Dev Comchain :** [Florian Dubath](https://github.com/orgs/Lokavaluto/people/FlorianDubath)
* **Dev APIs :** [Nicolas Jeudy](https://github.com/njeudy), [Stéphan Sainléger](https://github.com/stephansainleger), [Valentin Lab](https://github.com/vaab), [Florian Dubath](https://github.com/orgs/Lokavaluto/people/FlorianDubath)

## Communication tools

The main communication tool is [Lokavaluto's Rocket Chat](https://chat.lokavaluto.fr)

The discussions about the project are gathered in the channel [#projet_monnaie_numerique](https://chat.lokavaluto.fr/channel/projet_monnaie_numerique)


## General documentation

* [Project board](https://lokavaluto.fr/mail/view?access_token=b4f18b00-20c5-4e42-8026-4c059e0f4064&model=project.project&res_id=7)
* [Nextcloud repository](https://drive.lokavaluto.fr/s/NTJj5po5LsRn4od)
  * [Functional specifications](https://drive.lokavaluto.fr/s/bqw6H9PHjxjfeoz)
  * [Meeting minutes](https://drive.lokavaluto.fr/s/JbRNba28JdP5yBM)
* [Meeting minutes](https://drive.lokavaluto.fr/s/jSM2NZz5aaBHmwT)


***

# Development resources

## Monujo Mobile App development

* [Application Layout (last version)](https://invis.io/PN1055VCW76G#/444051275_LO_HP) 
* [Test the application on Android](https://play.google.com/apps/testing/com.lokavaluto.lokavaluto)
* [Set-up of application development environment](https://docs.nativescript.org/start/quick-setup)

## Monujo Web App development

* [Github repository](https://github.com/Lokavaluto/lokavaluto-web-application)
* [Application Layout (last version)](https://www.figma.com/proto/cPgeQkODWy74rNjsTONx7v/Loka-Web-App?page-id=301%3A236&node-id=305%3A7&viewport=-482%2C122%2C0.4156624674797058&scaling=scale-down-width) 
* [Dev instance](https://monujo.dev.lokavaluto.fr)

## LokAPI development

* [lokapi Github repository](https://github.com/Lokavaluto/lokapi)
* [lokapi API](https://lokavaluto.github.io/lokapi/)
* [Process specifications](https://docs.elabore.coop/s/IYbFfbWB5#)

## Odoo specific

* [Dev instance](https://odoo12.dev.lokavaluto.fr/)
* [API Documentation](https://odoo12.dev.lokavaluto.fr/api-docs)
* [API key creation](https://doc.myceliandre.fr/lokavaluto-openapi-doc#)
* [Stripe Credit Cards for tests](https://stripe.com/docs/testing)

## Cyclos specific

* [Discussions on the processes](https://codimd.dev.myceliandre.fr/s/Hxyc3gZrq#)
* [Dev instance](https://cyclos.dev.lokavaluto.fr)
* [Cyclos API](https://cyclos.dev.lokavaluto.fr/api)

## Biletujo specific

* [Discussions on the processes](https://codimd.dev.myceliandre.fr/s/KwDAmoakq)
* [Proposition of key management process](https://drive.lokavaluto.fr/s/az6nzL7H9ZCECxd)
* Libraries to connect to comchain:
  * [JS library](https://github.com/com-chain/JSC3L)
  * [Python library](https://github.com/com-chain/PythonClient)
* [Webhook test page](https://com-chain.org/TestingWebhook/pay.php)
* Comchain test/dev accounts: 
  * [Access key repository](https://drive.lokavaluto.fr/s/xj57x7nZkf9g8wP)
  * [How to use test accounts](https://drive.lokavaluto.fr/s/2RLitLjFnScB2zq)
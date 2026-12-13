[English](https://github.com/Zhortein) · **Français**

# David Renard · Zhortein

Je suis **architecte logiciel, chef de projet et développeur**. Je conçois des logiciels depuis plus de vingt ans et je dirige [Isatis Concept](https://github.com/Isatis-Concept), l’entreprise que j’ai fondée près de Dijon.

Pour relier une boutique en ligne à un logiciel de gestion, je commence par demander aux utilisateurs de me montrer comment ils traitent une commande. Où perdent-ils du temps ? Quelles étapes préfèrent-ils garder sous leur contrôle ? Avec eux et l’équipe de développement, je définis les priorités de la première version en tenant compte du budget et des délais.

Ces échanges guident mes choix d’architecture. Si l’API du logiciel de gestion ne répond plus, comment reprendre la synchronisation sans créer de commande en double ? J’automatise aussi les déploiements et je veille au bon fonctionnement de l’application en production.

## Un dimanche de 23 heures

« Je voudrais voir les commandes du jour. » S’agit-il des commandes passées, payées ou expédiées ? Et si plusieurs agences utilisent la même application, dans quel fuseau horaire commence la journée ?

À Dijon, le dimanche 29 mars 2026 a duré 23 heures. Si le filtre ajoute 24 heures à minuit, il inclut aussi la première heure du lundi.

J’aime voir une question métier devenir un test automatisé. Dans [Datatable Bundle](https://github.com/Zhortein/datatable-bundle), le filtre utilise les deux minuits successifs du fuseau choisi. Le [test PHPUnit](https://github.com/Zhortein/datatable-bundle/blob/783cfb892ade493b6d626c0d8da205a544775a0e/tests/Unit/Doctrine/DoctrineDayRangeTest.php#L30-L46) vérifie précisément ce cas pour `Europe/Paris`.

## Deux autres choix d’architecture

Je partage ici quelques composants open source que je développe avec PHP et Symfony.

- **Que reste-t-il dans le journal d’audit si la transaction échoue ?** [Auditable Bundle](https://github.com/Zhortein/auditable-bundle) propose un mode transactionnel strict. Ce [test d’intégration PostgreSQL](https://github.com/Zhortein/auditable-bundle/blob/c834e48d808420334a55a179bb7f63046b574976/tests/Integration/PostgreSql/TransactionalAtomicityIntegrationTest.php#L87-L113) vérifie que la modification métier et sa trace sont annulées ensemble.
- **De quel site vient une visite ?** [SeoTrackingBundle](https://github.com/Zhortein/seo-tracking-bundle) mesure les pages vues et les campagnes UTM. Pour le site d’origine, [ce normaliseur](https://github.com/Zhortein/seo-tracking-bundle/blob/42beb170e74c703f8a6995c0060550a2236905e1/src/Tracking/Referrer/TrackingReferrerNormalizer.php) conserve le nom d’hôte et écarte les chemins et les paramètres de l’URL.

J’ai beaucoup appris en lisant le code des autres. À mon tour, je publie mes tests pour que chacun puisse comprendre et discuter mes choix. Un cas m’a échappé ? Une issue avec un exemple reproductible est la bienvenue.

[Mon blog](https://www.david-renard.fr/) · [Mes paquets sur Packagist](https://packagist.org/packages/zhortein/) · [Travailler avec Isatis Concept](https://www.isatis-concept.fr/?utm_source=github&utm_medium=referral&utm_campaign=zhortein_profile&utm_content=fr_footer)

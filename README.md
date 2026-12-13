**English** · [Français](https://github.com/Zhortein/Zhortein/blob/main/README.fr.md)

# David Renard · Zhortein

I’m a **software architect, project manager and developer**. I’ve been building software for over 20 years and I run [Isatis Concept](https://github.com/Isatis-Concept), the company I founded near Dijon, France.

When I connect an online store to an order management system, I start by asking the people who process orders to walk me through one. Where do they lose time? Which steps would they prefer to keep under their control? Together with the users and the development team, I decide what to include in the first release given the budget and timeline.

Those conversations shape my architecture decisions. If the order management API stops responding, how can we resume syncing without duplicating an order? I also automate deployments and monitor the application in production.

## A 23-hour Sunday

“I’d like to see today’s orders.” Does that mean orders placed, paid for or shipped today? If several offices share the application, whose time zone defines the start of the day?

Sunday, March 29, 2026 lasted 23 hours in Dijon. Add 24 hours to midnight and the filter picks up the first hour of Monday’s orders too.

I love seeing a question about someone’s work turn into an automated test. In [Datatable Bundle](https://github.com/Zhortein/datatable-bundle), the filter uses two consecutive midnights in the selected time zone. This [PHPUnit test](https://github.com/Zhortein/datatable-bundle/blob/783cfb892ade493b6d626c0d8da205a544775a0e/tests/Unit/Doctrine/DoctrineDayRangeTest.php#L30-L46) covers that exact case for `Europe/Paris`.

## Two more design decisions

Here are a few open-source components I build with PHP and Symfony.

- **What happens to the audit trail when a transaction rolls back?** [Auditable Bundle](https://github.com/Zhortein/auditable-bundle) offers a strict transactional mode. This [PostgreSQL integration test](https://github.com/Zhortein/auditable-bundle/blob/c834e48d808420334a55a179bb7f63046b574976/tests/Integration/PostgreSql/TransactionalAtomicityIntegrationTest.php#L87-L113) checks that the business change and its audit entry roll back together.
- **Which site sent a visitor here?** [SeoTrackingBundle](https://github.com/Zhortein/seo-tracking-bundle) tracks page views and UTM campaigns. For the referring site, [this normalizer](https://github.com/Zhortein/seo-tracking-bundle/blob/42beb170e74c703f8a6995c0060550a2236905e1/src/Tracking/Referrer/TrackingReferrerNormalizer.php) keeps the hostname and discards URL paths and query parameters.

I’ve learned a lot from reading other people’s code. Sharing my design choices and the tests behind them is my way of giving back. Found a case I missed? Please open an issue with a small, reproducible example.

[My blog](https://www.david-renard.fr/) · [My packages on Packagist](https://packagist.org/packages/zhortein/) · [Work with Isatis Concept](https://www.isatis-concept.fr/?utm_source=github&utm_medium=referral&utm_campaign=zhortein_profile&utm_content=en_footer)

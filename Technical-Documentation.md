The software stack has 4 layers, and here's some doc about each layer:
* [Rea-app](https://github.com/django-rea/rea-app/wiki) user Interface, based on [React](https://github.com/django-rea/rea-app/wiki/Learning-Material#react), written in Javascript.
* API, based on [Graphql](http://graphql.org/), using [Graphene-Django](https://github.com/graphql-python/graphene-django).
* Back-end model and logic, based on [Django](https://www.djangoproject.com/), written in Python.
* Relational database: we use [SQLite](https://www.sqlite.org/) for development, and [PostgreSQL](https://www.postgresql.org/) for production.
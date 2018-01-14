The database-interaction repo is all about server-side services; it doesn't use the Angular framework at all. See the READMEs for usage instructions. This page describes some of the subtler development decisions.

## `db.gluer` vs `db.interface` vs `db.driver`

Consider an object of interest (like a "learning object") in two different abstract ways:
1) The theoretical "business rule", independent of how we use it. Model this as an "entity".
2) The key:value structure stored in a database. Model this with a "schema".

The client is responsible for modeling (1) as an entity. The services in this repo convert that entity to a "schema" object, then store it as (2).

- The `db.gluer` module provides the functions to convert between entities and schema objects.
- The `db.interface` interface _describes_ the functions to convert between schema objects and (2).
- The `db.driver` module (ex. `mongo.driver`) _implements_ the functions to convert between schema objects and (2).

Note that `db.gluer` is entirely independent of what sort of database we're using.

## Data Integrity

This repo does not implement an "ODM" like mongoose to manage data integrity (ex. foreign keys are valid), because they provide far more functionality than is really needed and may hurt runtime efficiency. This means data integrity must be ensured manually when implementing `db.interface`.

For example, `mongo.driver` implements most data integrity constraints by wrapping exposed functions around standard helper functions which exploit metadata in schema decorators (see `schema/README`) to know what to do. Auto-generated field constraints (ex. a learning outcome's `date` field is inherited from its `source`'s `date`) must be managed specially in the exposed function.

## Auto-deployment

CircleCI performs two deployment steps for each service (`lo-suggestion.service` and `db-interactor.service`) when the database-interaction repository is updated:

1) publish re-built Docker images to DockerHub's cyber4all organization

We are using DockerHub, rather than an AWS Docker repo, because it's the repo Docker uses by default (no configuration required) and it's what the Docker tutorial recommends. We are using Docker rather than Elastic Beanstalk because Kyle couldn't figure out how to use the latter for services.

2) deploy the new images via ssh to AWS instances

CircleCI creates an authentication file `database-interaction.pem` using the CircleCI environment variable `PEM_CONTENTS`, which is filled from the contents of the AWS-provided `.pem` file associated with the AWS instances. We are using ssh rather than the API to hook into AWS Container Services because the latter seems excessively difficult to navigate.
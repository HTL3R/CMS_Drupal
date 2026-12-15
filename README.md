# Drupal 11.5 (LTS)

    docker compose up -d

Open http://localhost:8081 and run the installer.

Database settings to enter in the installer:

| Field    | Value                      |
|----------|----------------------------|
| Database | `drupal`                   |
| Username | `drupal`                   |
| Password | `drupal`                   |
| Host     | `db` (under *Advanced*)    |
| Port     | `3306`                     |

Adminer: http://localhost:8181

## Notes
- The whole `/opt/drupal` tree (Composer project + webroot) lives in the `drupal-root`
  volume, so contrib modules installed with Composer survive restarts.
- Run Composer/Drush inside the container:

      docker compose exec drupal composer require drupal/admin_toolbar
      docker compose exec drupal vendor/bin/drush cr

- Reset everything: `docker compose down -v`

# Migrating to GeoServer 3

This guide describes how to update an existing `shogun-docker` installation from GeoServer 2.28 to GeoServer 3.0.3.
It covers all changes made in this repository for the upgrade (commit `feat: upgrade to GeoServer 3`) and the
manual steps needed for installations that have diverged from the defaults in this repository.

## Overview

| Area                    | GeoServer 2.28                                         | GeoServer 3.0.3                                                    |
|-------------------------|--------------------------------------------------------|--------------------------------------------------------------------|
| Docker image            | `docker.osgeo.org/geoserver:2.28.0`                    | `docker.osgeo.org/geoserver:3.0.3`                                 |
| Authentication          | Keycloak adapter filter `shogun-keycloak` (community)  | OpenID Connect filter `keycloak-sso` (extension `sec-oidc`)        |
| Keycloak role service   | Extension `sec-keycloak` (community, built manually)   | Extension `sec-keycloak-roles`                                     |
| GeoFence                | Extension `geofence-server-postgres`                   | Extension `geofence-server`                                        |
| GeoFence datasource     | `geofence-datasource-ovr.properties`                   | `geofence-datasource.properties` (new property names)              |
| JVM truststore mount    | `/etc/ssl/certs/java/cacerts`                          | `/opt/java/openjdk/lib/security/cacerts`                           |

GeoServer 3 is based on Spring 6 and Jakarta EE. Extensions and libraries built for GeoServer 2.x do **not** work with
GeoServer 3. Make sure every file in `shogun-geoserver/additional_libs` matches version 3.0.3.

## 1. Back up

GeoServer 3 updates the data directory and the GeoFence database schema on startup. A rollback to 2.28 is only
possible with a backup.

```bash
docker compose stop shogun-geoserver

# GeoServer data directory
tar czf geoserver_data_2.28.tar.gz -C shogun-geoserver geoserver_data

# GeoFence rules
docker exec -it shogun-postgis pg_dump -C -h localhost -p 5432 -U shogun geofence > ./geofence_2.28.sql
```

## 2. Update the Docker setup

In [common-services.yml](../common-services.yml), service `shogun-geoserver`:

```diff
-    image: docker.osgeo.org/geoserver:2.28.0
+    image: docker.osgeo.org/geoserver:3.0.3
     environment:
       EXTRA_JAVA_OPTS: -Xms1g -Xmx2g -DGEOSERVER_CSRF_WHITELIST=${GEOSERVER_CSRF_WHITELIST} -Dgwc.context.suffix=gwc
-      STABLE_EXTENSIONS: geofence-server-postgres,importer,sec-keycloak,web-resource
+      STABLE_EXTENSIONS: geofence-server,importer,sec-oidc,sec-keycloak-roles,web-resource
 ...
     volumes:
-      - ./shogun-geoserver/keystore/cacerts:/etc/ssl/certs/java/cacerts
+      - ./shogun-geoserver/keystore/cacerts:/opt/java/openjdk/lib/security/cacerts
```

## 3. Replace the extensions

Replace the archives in `shogun-geoserver/additional_libs`:

| Remove                                                  | Add                                              |
|---------------------------------------------------------|--------------------------------------------------|
| `geoserver-2.28.0-geofence-server-postgres-plugin.zip`  | `geoserver-3.0.3-geofence-server-plugin.zip`     |
| `geoserver-2.28.0-importer-plugin.zip`                  | `geoserver-3.0.3-importer-plugin.zip`            |
| `geoserver-2.28.0-sec-keycloak-plugin.zip`              | `geoserver-3.0.3-sec-oidc-plugin.zip`            |
|                                                         | `geoserver-3.0.3-sec-keycloak-roles-plugin.zip`  |
| `geoserver-2.28.0-web-resource-plugin.zip`              | `geoserver-3.0.3-web-resource-plugin.zip`        |

The archives are part of this repository. For other versions, download them from the
[GeoServer release page](https://geoserver.org/release/stable/). The self-built Keycloak community extension is no
longer needed.

## 4. Migrate the GeoFence datasource

GeoFence 3 reads its database connection from `geoserver_data/geofence/geofence-datasource.properties` and uses new
property names. Delete `geofence-datasource-ovr.properties` and create the new file:

```properties
geofence.datasource.url=jdbc:postgresql://shogun-postgis:5432/geofence
geofence.datasource.username=<POSTGRES_USER>
geofence.datasource.password=<POSTGRES_PASSWORD>
geofence.datasource.driver=org.postgresql.Driver

geofence.hibernate.hbm2ddl.auto=update
geofence.hibernate.default_schema=public

geofence.datasource.hikari.keepaliveTime=30000
```

Mapping of the old properties:

| Old (`-ovr.properties`)                                                      | New                                       |
|------------------------------------------------------------------------------|-------------------------------------------|
| `geofenceDataSource.url`                                                     | `geofence.datasource.url`                 |
| `geofenceDataSource.username`                                                | `geofence.datasource.username`            |
| `geofenceDataSource.password`                                                | `geofence.datasource.password`            |
| `geofenceDataSource.driverClassName`                                         | `geofence.datasource.driver`              |
| `geofenceEntityManagerFactory.jpaPropertyMap[hibernate.hbm2ddl.auto]`        | `geofence.hibernate.hbm2ddl.auto`         |
| `geofenceEntityManagerFactory.jpaPropertyMap[hibernate.default_schema]`      | `geofence.hibernate.default_schema`       |
| `geofenceVendorAdapter.databasePlatform`, `testOnBorrow`, `validationQuery`  | dropped (HikariCP handles this; see `keepaliveTime`) |

All four `geofence.datasource.*` connection properties are required. The password can be stored encrypted: prefix
it with `plain:` and GeoFence encrypts it on the next startup and rewrites the line.

Also delete the GeoFence authentication provider `geoserver_data/security/auth/geofence/`. It was not referenced in
`security/config.xml` and its class no longer exists in GeoFence 3.

## 5. Migrate authentication to OpenID Connect

The Keycloak adapter (`shogun-keycloak` filter) is replaced by the OpenID Connect filter of the `sec-oidc`
extension.

### 5.1 Replace the filter

Delete `geoserver_data/security/filter/shogun-keycloak/` and add
[`geoserver_data/security/filter/keycloak-sso/config.xml`](../shogun-geoserver/geoserver_data/security/filter/keycloak-sso/config.xml).
The important settings:

| Setting                                                  | Value                                         | Meaning                                                                    |
|----------------------------------------------------------|-----------------------------------------------|----------------------------------------------------------------------------|
| `oidcClientId` / `oidcClientSecret`                      | `shogun-geoserver` / `<client secret>`        | Keycloak client; the secret must match the one in Keycloak                 |
| `oidcDiscoveryUri`, `oidcTokenUri`, `oidcAuthorizationUri`, `oidcUserInfoUri`, `oidcJwkSetUri`, `oidcLogoutUri` | `https://<KEYCLOAK_HOST>/auth/realms/SHOGun/...` | Keycloak endpoints; set by `setEnvironment.sh` |
| `baseRedirectUri`, `oidcRedirectUri`, `postLogoutRedirectUri` | `https://localhost/geoserver/...`        | Public GeoServer URL; **adjust for production hosts**                      |
| `enableResourceServerMode`                               | `true`                                        | Accepts bearer tokens (replaces `bearer-only` of the old adapter)          |
| `roleSource` / `tokenRolesClaim`                         | `AccessToken` / `resource_access.shogun-geoserver.roles` | Roles are read from the client roles in the access token        |
| `keycloakUseCompositeRoles`                              | `true`                                        | Resolves composite roles                                                   |

With the old adapter, roles came from the `default` role service. Now they come from the access token. Check that
the client roles of `shogun-geoserver` in Keycloak still map to the roles used in your GeoFence rules and layer
security.

### 5.2 Update the filter chains

In `geoserver_data/security/config.xml`:

```diff
     <filters name="web" ...>
       <filter>rememberme</filter>
       <filter>form</filter>
+      <filter>keycloak-sso</filter>
       <filter>anonymous</filter>
     </filters>
 ...
     <filters name="rest" ...>
-      <filter>shogun-keycloak</filter>
       <filter>basic</filter>
+      <filter>keycloak-sso</filter>
       <filter>anonymous</filter>
     </filters>
 ...
     <filters name="default" ...>
-      <filter>shogun-keycloak</filter>
+      <filter>keycloak-sso</filter>
       <filter>anonymous</filter>
     </filters>
   </filterChain>
   <rememberMeService>
     <className>org.geoserver.security.rememberme.GeoServerTokenBasedRememberMeServices</className>
-    <key>geoserver</key>
   </rememberMeService>
```

Effects:

- The GeoServer web UI now offers a login via Keycloak in addition to the form login.
- The `rest` chain tries Basic Auth before OIDC, so scripts using the GeoServer `admin` user keep working.
- Existing remember-me cookies may become invalid; users then have to log in again once.

You can also make these changes in the GeoServer web UI (*Security → Authentication*) instead of editing the files.

### 5.3 Update the Keycloak role service

The role service `shogun-keycloak` is now provided by `sec-keycloak-roles`. Keycloak runs with
`KC_HTTP_RELATIVE_PATH=/auth`, and the new extension expects the full base path. In
`geoserver_data/security/role/shogun-keycloak/config.xml`:

```diff
-  <serverURL>http://shogun-keycloak:8080</serverURL>
+  <serverURL>http://shogun-keycloak:8080/auth</serverURL>
```

### 5.4 Check the Keycloak client

The `shogun-geoserver` client in Keycloak now also serves the browser login of the GeoServer UI. Check in the
Keycloak admin console (realm `SHOGun` → *Clients* → `shogun-geoserver`):

- *Client authentication* is on and *Standard flow* is enabled.
- *Valid redirect URIs* contains `https://<your-host>/geoserver/web/login/oauth2/code/oidc` (the default export
  allows `/*`).
- *Valid post logout redirect URIs* contains `https://<your-host>/geoserver/web/`.
- The client secret matches `oidcClientSecret` in `keycloak-sso/config.xml` **and** `clientSecret` in
  `role/shogun-keycloak/config.xml`. If you regenerate the secret, update both files.

## 6. Update the truststore

The GeoServer 3 image ships its JDK in `/opt/java/openjdk`, so the truststore mount moved (see step 2). The mounted
file replaces the JDK's own truststore. It therefore has to be a **complete** truststore (the JDK's default CAs plus
the self-signed nginx certificate), not only the local certificate. The `cacerts` file in this repository has been
replaced accordingly.

`setEnvironment.sh` imports the nginx certificate into this file (alias `DEV`) and now also writes `KEYCLOAK_HOST`
into the OIDC endpoints of `keycloak-sso/config.xml`. Run it after pulling the changes:

```bash
./setEnvironment.sh update
```

## 7. Start and verify

```bash
docker compose up -d --force-recreate shogun-geoserver
docker compose logs -f shogun-geoserver
```

Check that:

1. GeoServer starts without errors and lists the extensions from step 3 (*About & Status → Modules* in the web UI).
2. The GeoFence rules are present (*Security → Data → GeoFence Data Rules*).
3. The GeoServer web UI login via Keycloak works and the logged-in user has the expected roles.
4. Layers secured by GeoFence load in the SHOGun GIS client for a logged-in user (bearer token) and are denied for
   anonymous users.
5. REST calls with Basic Auth (`admin` user) still work.

## Troubleshooting

Three additional logging profiles are available in `geoserver_data/logs`. Select them in the web UI under
*Settings → Global → Logging Profile*:

| Profile               | Use for                                                                                  |
|-----------------------|------------------------------------------------------------------------------------------|
| `OIDC_LOGGING`        | Login and bearer token problems (`sec-oidc`, Spring Security OAuth2)                     |
| `GEOFENCE_LOGGING`    | Rules not applied, datasource errors (GeoFence at trace level)                           |
| `JWT_HEADERS_LOGGING` | Only relevant if you additionally install the `jwt-headers` extension (not installed by default) |

Common problems:

- **`PKIX path building failed` on login or token validation:** the nginx certificate is missing from the
  truststore, or the mount still points to `/etc/ssl/certs/java/cacerts`. Repeat step 6.
- **SSL errors for external services (e.g. remote WMS) after the upgrade:** the mounted `cacerts` only contains the
  local certificate. Use a complete truststore (step 6).
- **Logged in, but no access to secured layers:** check `tokenRolesClaim` and the client roles in Keycloak
  (step 5.1).
- **GeoFence fails to start with a datasource error:** one of the four required `geofence.datasource.*` properties
  is missing or still uses the old name (step 4).

## Rollback

```bash
docker compose stop shogun-geoserver
rm -rf shogun-geoserver/geoserver_data
tar xzf geoserver_data_2.28.tar.gz -C shogun-geoserver
docker exec -i shogun-postgis psql -U shogun -c "DROP DATABASE geofence;"
docker exec -i shogun-postgis psql -U shogun < ./geofence_2.28.sql
git checkout <commit before the GeoServer 3 upgrade> -- common-services.yml shogun-geoserver setEnvironment.sh
docker compose up -d shogun-geoserver
```

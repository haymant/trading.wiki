# Operational Model

## Database migration

* Migration tool: Flyway with Gradle
* Migration scripts: /core/src/main/resources/migration/

### Migration with Gradle

```
cd {project root}/core
gradle flywayMigrate -i
```
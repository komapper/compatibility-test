# compatibility-test

[![Build](https://github.com/komapper/compatibility-test/actions/workflows/build.yml/badge.svg)](https://github.com/komapper/compatibility-test/actions/workflows/build.yml)

Checks that the latest Komapper works with the following versions of Kotlin and KSP.

| Job            | Versions                                  | Updated by |
|----------------|-------------------------------------------|------------|
| latest Kotlin  | `gradle.properties`                       | Renovate   |
| minimum Kotlin | `matrix` in `.github/workflows/build.yml` | Hand       |

Renovate merges its updates when the build passes. If the build fails for an update of Kotlin, KSP, or
Komapper, look into the incompatibility. Raise the versions of the "minimum Kotlin" job and the JDK when
Komapper raises its requirements.

To test other versions:

```bash
./gradlew build -PkomapperVersion=8.0.1 -PkotlinVersion=2.4.21 -PkspVersion=2.3.16
```

For the versions that older Komapper releases support, see the
[compatibility matrix](https://github.com/komapper/komapper#compatibility-matrix).

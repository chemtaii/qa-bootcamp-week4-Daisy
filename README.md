# QA Bootcamp, Week 4: Java

A Maven project for practising Java development and automated testing. It builds on the profile validator implemented in TypeScript in Week 2 and Python in Week 3.

## What is in it

| Path | What it contains |
| --- | --- |
| `src/main/java/.../validator` | Java profile validator with notification validation and notification labels |
| `src/test/java/.../validator` | Eight JUnit tests covering the profile validator |
| `src/test/java/.../api` | Three REST Assured tests for the Toolshop API |
| `pom.xml` | Maven configuration, dependencies and versions |

## Profile Validator

The `ProfileValidator` class contains two methods:

- `isNotified(User user)` returns `true` when notifications are enabled and `false` when they are disabled or missing.
- `notificationLabel(User user)` returns:
  - `"on"` when notifications are enabled.
  - `"off"` when notifications are disabled.
  - `"not set"` when the user, settings or notifications value is missing.

The validator checks for missing values before accessing nested objects to avoid `NullPointerException`.

## Running the tests

The project includes a Maven wrapper, so Maven does not need to be installed separately.

On Windows, run:

```powershell
.\mvnw.cmd test
```

To run only the profile validator tests:

```powershell
.\mvnw.cmd test -Dtest=ProfileValidatorTest
```

To run only the Toolshop API tests:

```powershell
.\mvnw.cmd test -Dtest=ToolshopApiTest
```

### Expected results

The full test suite contains 11 tests:

- 8 profile validator tests.
- 3 Toolshop API tests.

Expected result: `Tests run: 11, Failures: 0, Errors: 0`.

## Java version

JDK 17 or newer is required. JDK 21 is recommended.

Check your installed version using:

```powershell
java -version
```

## Can't install Java?

Open this repository on GitHub, choose Code, then Codespaces, then Create codespace. The `.devcontainer` folder sets up Java and Maven for you. Codespaces has a monthly free allowance, so use it only if a local install fails.
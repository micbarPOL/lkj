# Moj Projekt

Aplikacja rezerwacyjna dla administratorów, trenerów i uczniów. Repozytorium zawiera obecnie szkielet frontendu oraz podstawową infrastrukturę AWS dla środowiska `dev`.

## AWS dev

Infrastruktura działa w regionie `us-west-2` i obejmuje:

- prywatny bucket S3,
- publiczny adres CloudFront z OAC,
- Cognito User Pool z grupami `admin`, `trainer`, `student`,
- wdrażanie przez GitHub Actions i OIDC bez statycznych kluczy AWS.

Szczegóły i komendy wdrożeniowe znajdują się w `docs/aws-dev.md`.

## Frontend

Aktualny frontend demonstracyjny znajduje się w `web/index.html`. Każdy push do gałęzi `dev`, który zmienia katalog `web/`, uruchamia workflow wdrożeniowy.

## Dokumentacja

- `docs/aws-dev.md` — infrastruktura AWS, wdrażanie i kolejne etapy.
- `infra/cloudformation/dev.yml` — źródło infrastruktury CloudFormation.
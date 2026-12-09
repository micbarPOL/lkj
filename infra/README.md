# LKJ — infrastruktura AWS dev

## Stan obecny

Środowisko `dev` działa w regionie `us-west-2` i na koncie `304765577029`.

- Prywatny bucket S3 z blokadą dostępu publicznego i wersjonowaniem.
- CloudFront z Origin Access Control i domyślnym adresem `*.cloudfront.net`.
- Cognito User Pool z logowaniem e-mailowym i grupami `admin`, `trainer`, `student`.
- Rola IAM dla GitHub Actions, ograniczona do repozytorium `micbarPOL/lkj` i gałęzi `dev`.
- GitHub OIDC zamiast długotrwałych kluczy AWS.

## Wdrożenie infrastruktury

Wymaga lokalnego AWS CLI z uprawnieniami do CloudFormation, S3, CloudFront, Cognito oraz IAM:

```bash
aws cloudformation deploy \
  --region us-west-2 \
  --stack-name lkj-dev \
  --template-file infra/cloudformation/dev.yml \
  --capabilities CAPABILITY_NAMED_IAM
```

Po utworzeniu stosu odczytaj dane:

```bash
aws cloudformation describe-stacks \
  --region us-west-2 \
  --stack-name lkj-dev \
  --query 'Stacks[0].Outputs'
```

## Automatyczny deploy frontendu

Każdy push gałęzi `dev`, który zmienia `web/`, uruchamia `.github/workflows/deploy-dev.yml`. Workflow:

1. zakłada rolę IAM przez OIDC,
2. odczytuje nazwę bucketu i ID CloudFront ze stosu,
3. synchronizuje katalog `web/` z S3,
4. czyści cache CloudFront.

Nie zapisuj kluczy `AWS_ACCESS_KEY_ID` ani `AWS_SECRET_ACCESS_KEY` w GitHub Secrets.

## Następne etapy

1. API Gateway HTTP API i Lambda.
2. DynamoDB dla trenerów, dostępności oraz rezerwacji z atomowym warunkiem unikania konfliktów.
3. Cloudflare jako CNAME do CloudFront oraz certyfikat ACM w `us-east-1` po wyborze domeny.
4. SES: weryfikacja domeny, DKIM oraz oddzielny nadawca dla każdego środowiska.
5. Osobne zasoby lub konta dla `test` i `prod`.

## Zasady bezpieczeństwa

- API autoryzuje tokeny Cognito i sprawdza grupy `admin`, `trainer`, `student` po stronie serwera.
- Grupy w tokenie nie zastępują autoryzacji konkretnej operacji na zasobie.
- Rezerwacja musi używać atomowego zapisu warunkowego.
- Przed produkcją należy dodać retencję logów, alarmy kosztowe i polityki danych osobowych.

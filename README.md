# CI/CD Templates

Centralne repozytorium wielokrotnego użytku (*Reusable Workflows* GitHub Actions) dla platformy wdrożeniowej `parking-platform`.

## Szablony

- `.github/workflows/docker-ci.yml` – skan sekretów (`Gitleaks`), budowa obrazów Docker (`linux/amd64`), skan podatności (`Trivy` – blokada na `CRITICAL,HIGH`), uwierzytelnianie AWS OIDC i publikacja do Amazon ECR.
- `.github/workflows/helm-ci.yml` – skan sekretów (`Gitleaks`), walidacja chartów Helm (`helm lint --strict`), weryfikacja wyrenderowanych manifestów Kubernetes (`kubeconform -strict`) oraz walidacja YAML dla Argo CD i `external-values`.
- `.github/workflows/terraform-ci.yml` – skan sekretów (`Gitleaks`), kontrola formatowania (`terraform fmt -check`), walidacja warstw `foundation` i `dev` (`terraform validate`) oraz skan IaC (`Trivy`).

## Zasady wersjonowania

Wszystkie repozytoria konsumujące odwołują się wyłącznie do gałęzi `main` (`@main`). Zmiany rozwijane są na gałęzi `dev` i wdrażane przez Pull Request do `main`.

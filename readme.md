# Материалы для сдачи диплома

Стенд поднят 2026-12-10 после пересоздания Managed Kubernetes через Terraform.

## Репозитории

| Назначение | URL |
|---|---|
| Terraform + Ansible + мониторинг | https://github.com/sokkos1995/devops-diploma-infra |
| Тестовое приложение + Dockerfile + k8s + CI/CD | https://github.com/sokkos1995/devops-dimploma-app |

## Облако и Kubernetes

- Каталог / папка: `b1g51e8snmd071om17j0` / `b1gkfhvrdn8er82j6v3s`
- Кластер: Managed Kubernetes `diploma`, региональный мастер, preemptible worker
- Container Registry: `diploma` (`crp1ga1cgkv6mfhh652q`)
- State bucket: `diploma-tfstate-b1gkfhvrdn8er82j6v3s`
- Проверка кластера: `diploma-infra/ansible/playbook.yml`

## Docker image

`cr.yandex/crp1ga1cgkv6mfhh652q/home:v1.0.0` (также тег `latest`)

## Live URLs (HTTP :80)

| Сервис | URL | Доступ |
|---|---|---|
| Приложение | http://153.51.184.213/ | открыто (по IP) |
| Приложение (DNS) | http://diploma.netology-kdsoko.com/ | после делегирования NS |
| Grafana | http://153.51.184.213/grafana | `admin` / `diploma-admin` |

A-запись в Cloud DNS: `diploma.netology-kdsoko.com` → `153.51.184.213` (зона `hw03-zone` / `netology-kdsoko.com.`).

Чтобы FQDN открывался в браузере, у регистратора домена `netology-kdsoko.com` NS должны быть `ns1.yandexcloud.net` и `ns2.yandexcloud.net`. Без делегирования публичный DNS отвечает NXDOMAIN — остаётся доступ по IP.

> С этой локальной сети возможен TLS/HTTP timeout до публичных IP ЯО; для демонстрации открывать URL из обычного интернета / другой сети (телефон через LTE и т.п.).

## CI/CD

- Infra Terraform pipeline: `.github/workflows/terraform.yml`  
  PR → `terraform plan`, push в `main` → `terraform apply`  
  Скриншоты: вкладка Actions репозитория `devops-diploma-infra` (и PR `chore/diploma-finish`).
- App CI/CD: `.github/workflows/app.yml`  
  push в `main` → pytest + build/push; тег `v*` → push с version label + deploy в Kubernetes.
- UI CI: https://github.com/sokkos1995/devops-diploma-infra/actions и https://github.com/sokkos1995/devops-dimploma-app/actions

## Как поднять стенд с нуля

См. [diploma-infra/README.md](diploma-infra/README.md): bootstrap → infra apply → `k8s/install-cluster.sh` → деплой приложения (тег `v*` или `kubectl apply`).

## Примечание по jump-VM

Из-за нестабильного TLS с локальной машины к API Kubernetes установка мониторинга и деплой приложения выполнялись через временную ВМ в VPC (serial console). Конфиги и CI для штатного пути сохранены в репозиториях.

## Скриншоты / ссылки CI

- Terraform plan (PR): https://github.com/sokkos1995/devops-diploma-infra/actions/runs/48508080323
- Terraform apply (main): https://github.com/sokkos1995/devops-diploma-infra/actions/runs/48508449500
- App tag deploy `v1.0.0`: https://github.com/sokkos1995/devops-dimploma-app/actions/runs/48507202699
- Локальные PNG: [`submission-screenshots/`](submission-screenshots/)


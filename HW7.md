# ДЗ 7: Helm и GitOps

- Код: ветка `week7` этого репозитория.
- Конфигурация: https://github.com/EugeneMNS/devops-gitops
- Приложение: https://hw3.novik.tech
- Argo CD: https://argocd.hw3.novik.tech

## Деплой

Push в `week7` запускает `.github/workflows/deploy.yml`:

1. TypeScript-проверки backend и frontend.
2. Сборка обоих образов для `linux/amd64` с тегом `sha-<полный SHA>`.
3. PR в `devops-gitops`, меняющий только два тега в
   `helm/myapp/values-production.yaml`. После успешных проверок PR сливается squash.
4. `argocd app sync myapp --grpc-web` и ожидание `Synced / Healthy`.
5. Проверка HTTPS, `/api/ready`, точного SHA в `/api/health` и `make e2e-deployed`.

CI использует `DOCKER_USER`, `DOCKER_PASS`, `GITOPS_TOKEN`, `ARGOCD_AUTH_TOKEN`
и переменные `VITE_API_URL`, `ARGOCD_SERVER`. Прямого подключения CI к Kubernetes
и workflow `deploy-k8s.yml` в week7 нет.

`GITOPS_TOKEN` ограничен репозиторием `devops-gitops`: Contents и Pull requests —
Read and write. Токен Argo CD разрешает только `get` и `sync` приложения
`default/myapp` и чтение проекта `default` для CLI. Оба токена выпущены на 30 дней; перед 31 декабря 2026 года их
нужно заменить в Actions secrets.

## Кластер и секреты

Postgres установлен отдельным Helm-релизом `postgres`, вне Argo CD.
StatefulSet использует прежний PVC `data-postgres-0`; при миграции PVC и
`dockerhub-cred` сохраняются. Перед переключением сделана приватная резервная
копия ресурсов week6 и дамп БД.

Application `myapp` читает публичный GitOps-репозиторий по HTTPS, следит за `main`
и включает `prune` / `selfHeal`. Backend запускается с UID/GID 1000, без повышения
привилегий, с read-only корнем и отдельным writable `emptyDir` для `/tmp`.

Значения секретов в GitOps зашифрованы SOPS + age. Приватный ключ хранится локально
в `~/.config/sops/age/keys.txt` (права 0600) и в Kubernetes Secret
`argocd/helm-secrets-private-keys`; в GitHub он не передаётся. Сохраните резервную
копию ключа в защищённом хранилище для восстановления кластера.

Установлен Argo CD chart `10.2.2` / app `v3.4.6`, helm-secrets `4.7.6`.
Library chart, дополнительные DevSecOps-сканы и worker-нода не входят в это решение.

## Проверка

С локального компьютера:

```bash
make smoke-deployed
make e2e-deployed
curl -fsS https://hw3.novik.tech/api/health
```

На VPS у пользователя `deploy`:

```bash
export KUBECONFIG="$HOME/.kube/config"
kubectl -n argocd get pods,ingress,certificate
kubectl -n argocd get application myapp
kubectl get deploy,sts,svc,cm,pvc
kubectl exec deploy/backend -- id
kubectl exec deploy/backend -- touch /hack       # ожидается Read-only file system
kubectl exec deploy/backend -- sh -c 'touch /tmp/hw7-check && rm /tmp/hw7-check'
```

Ссылка для сдачи: https://github.com/EugeneMNS/devops-hometask-01/tree/week7

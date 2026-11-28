# SecretAppCD

맞장구(SecretApp) 배포 매니페스트. 워클리의 worklyCD와 같은 방식이다.

- `cd/` — 쿠버네티스 매니페스트. ArgoCD가 이 폴더를 보고 클러스터에 반영한다.
- 이미지 태그는 SecretApp의 GitHub Actions(`.github/workflows/site.yml`, bump-manifest)가 `main-<sha>`로 바꿔 커밋한다. 손으로 고치지 않는다.
- `argocd/` — ArgoCD Application. 처음 한 번 `kubectl apply -n argocd -f argocd/matjanggu.yaml`.

| 파일 | 내용 |
|---|---|
| `cd/site-pod.yaml` | 공개 웹(Next.js, site/) Deployment |
| `cd/site-svc.yaml` | Service (3000) |
| `cd/ingress.yaml` | 도메인 · TLS(cert-manager letsencrypt-prod) |

도메인은 `saju.workly.info`. DNS에서 이 이름을 workly.info와 같은 인그레스 주소로 보낸다.

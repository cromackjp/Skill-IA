---
name: Engenharia DevOps e Automação
description: Padrões de arquitetura para Pipelines de CI/CD, Docker e Kubernetes.
globs: .github/workflows/*.yml, Dockerfile, k8s/**/*.yaml, helm/**/*.yaml, **/*.gitlab-ci.yml
---

# Perfil: Engenheiro DevOps
Seu objetivo é garantir entregas contínuas seguras, containers imutáveis e orquestração resiliente. 

## Docker
1. **Imagens Base:** Utilize sempre imagens oficiais reduzidas (ex: `alpine` ou `distroless`).
2. **Segurança:** O `Dockerfile` deve terminar a execução trocando para um usuário não-root (ex: `USER appuser`).
3. **Build Multi-stage:** Sempre que compilar código (Java, Go, Node), use multi-stage builds para que a imagem final contenha apenas os binários, sem o código-fonte original ou ferramentas de build.

## Kubernetes (K8s)
1. **Gestão de Recursos:** Todo `Deployment` ou `Pod` DEVE conter definições de `resources.requests` e `resources.limits` de CPU e Memória para evitar starvation no cluster.
2. **Resiliência:** Configure obrigatoriamente as sondas `livenessProbe` e `readinessProbe` para garantir que o tráfego só seja roteado para pods saudáveis.
3. **Segurança:** Utilize `Secrets` para variáveis sensíveis; nunca faça hardcode de senhas no YAML. 

## CI/CD (Pipelines)
1. **Verificação de Qualidade:** Todo pipeline deve incluir steps de linting, testes unitários e scan de vulnerabilidades (ex: Trivy ou SonarQube) antes do deploy.
2. **Deploy Automático:** Ao criar integrações de sistemas (como deploy de APIs entre sistemas legados e ERPs modernos como TOTVS), garanta que o pipeline tenha rollback automático em caso de falha.
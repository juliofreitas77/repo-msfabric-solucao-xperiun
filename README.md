# Solução Completa de Dados com Microsoft Fabric

> 🚧 **Projeto em construção.** Este repositório registra, commit a commit, a implementação de uma solução de dados de ponta a ponta no Microsoft Fabric, com versionamento, CI/CD e governança.

## Sobre o projeto

Implementação prática do curso **Soluções Completas no Microsoft Fabric** da [Xperiun](https://xperiun.com), o 3º curso da trilha de Microsoft Fabric.

O foco vai além de construir pipelines. A ideia é operar a solução como em um ambiente corporativo:

- Itens do Fabric versionados no Git
- Deploy automatizado entre ambientes (Dev → Test → Prod)
- Camadas Bronze, Silver e Gold com arquitetura medalhão
- Modelos semânticos gerenciados como código (TMDL)
- Tabelas Delta otimizadas e monitoramento de capacidade

## Arquitetura

<!-- Incluir aqui uma imagem do diagrama: ![Arquitetura](docs/arquitetura.png) -->

```
Fonte de dados ──► Bronze (Lakehouse) ──► Silver (Lakehouse) ──► Gold (Shortcuts + Dataflows)
                                                                       │
                                                                       ▼
                                                        Modelo Semântico ──► Power BI

Git (Azure DevOps / GitHub) ──► Branch Workspace / PR ──► Deployment Pipeline (Dev → Test → Prod)
```

## Stack

| Área | Tecnologias |
|---|---|
| Plataforma | Microsoft Fabric (Lakehouse, Notebooks, Dataflows Gen2) |
| Versionamento | Git no Fabric, Azure DevOps Repos, GitHub |
| CI/CD | Deployment Pipelines, Branch Workspaces, Variable Library |
| Segurança | Grupos de segurança no Microsoft Entra ID (Azure) |
| Armazenamento | Delta Lake, OneLake Shortcuts |
| Modelagem | Semantic Models, TMDL, Tabular Editor, Semantic Link Labs |
| Monitoramento | Fabric Capacity Metrics |

## Estrutura do repositório

<!-- Atualizar conforme o projeto crescer -->

```
├── bronze/            # Itens da camada Bronze
├── silver/            # Itens da camada Silver
├── gold/              # Shortcuts e Dataflows da camada Gold
├── semantic-models/   # Modelos semânticos (TMDL)
├── docs/              # Diagramas e prints
└── README.md
```

## Roadmap

- [x] **Git no Fabric:** integração com Azure DevOps e GitHub, grupos de segurança e primeiros commits
- [ ] **CI/CD:** branch workspaces, pull requests, deployment pipelines (Bronze, Silver e Master) e Variable Library
- [ ] **Camada Gold:** shortcuts (inclusive dinâmicos), Dataflows Gen2 e o deploy deles
- [ ] **Modelos semânticos:** criação, deploy e atualização via TMDL, Tabular Editor e Semantic Link Labs
- [ ] **Otimização Delta:** OPTIMIZE e VACUUM, automação e custom environment
- [ ] **Capacidades e segurança:** Capacity Metrics, throttling, bursting e smoothing

## Aprendizados

<!-- Preencher a cada etapa concluída -->

### 1. Git no Fabric ✅

**O que aprendi**

- **Por que versionar no Fabric:** histórico de alterações, possibilidade de rollback, trabalho em equipe e base para as esteiras de CI/CD das próximas etapas.
- **Integração nativa Fabric + Git:** conexão de um workspace a um repositório e branch; os itens do workspace (notebooks, pipelines, lakehouses etc.) passam a ser salvos como arquivos de definição no repositório.
- **Segurança e acessos:** uso de grupos de segurança no Azure (Microsoft Entra ID) para controlar quem acessa o workspace e o repositório, em vez de dar permissão usuário a usuário.
- **Azure DevOps Repos:** criação do projeto e do repositório que recebe o código do workspace.
- **Primeiros commits pelo Fabric:** uso do painel *Source control* para fazer commit dos itens, atualizar o workspace a partir do repositório e acompanhar o status de cada item (alterado, sincronizado, com conflito).
- **Modelos semânticos padrão (default):** os cuidados e as limitações desses modelos no versionamento.

**Como apliquei neste projeto**

- Workspace do projeto conectado ao repositório Git.
- Primeiro commit com a estrutura inicial dos itens do workspace.

**O que foi difícil / o que faria diferente**

- _a preencher_

## Autor

**Júlio César Silva de Freitas**, Engenheiro de Dados
[LinkedIn](https://www.linkedin.com/in/j%C3%BAlio-c%C3%A9sar-s-freitas-01697323/) · [GitHub](https://github.com/juliofreitas77)

---

*Projeto desenvolvido com base no curso Soluções Completas no Microsoft Fabric, da Xperiun.*

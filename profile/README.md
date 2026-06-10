# ⛽ PostoRadar

**Sistema distribuído de monitoramento colaborativo de preços de combustível.**

Consulte os postos da sua cidade por **preço** e **proximidade**, e atualize os valores em **tempo real** — mantendo as informações sempre atuais pela própria comunidade de usuários.

> 🎓 Projeto da disciplina de **Sistemas Distribuídos** — UFRPE · Departamento de Computação

---

## 🧩 Módulos

| Repositório | Módulo | Descrição |
|---|---|---|
| [postoradar-frontend](https://github.com/PostoRadar/postoradar-frontend) | Frontend Web | Mapa interativo, filtros e atualização de preços |
| [postoradar-api](https://github.com/PostoRadar/postoradar-api) | API Principal | Núcleo REST; gerencia postos/preços e orquestra os serviços |
| [postoradar-auth](https://github.com/PostoRadar/postoradar-auth) | Autenticação | Cadastro, login e validação de tokens JWT |
| [postoradar-geo](https://github.com/PostoRadar/postoradar-geo) | Geolocalização | Cálculo de distância e ordenação por proximidade |
| [postoradar-history](https://github.com/PostoRadar/postoradar-history) | Histórico | Registro e consulta do histórico de preços |
| [postoradar-notifications](https://github.com/PostoRadar/postoradar-notifications) | Notificações | Propagação em tempo real via WebSocket |
| [postoradar-infra](https://github.com/PostoRadar/postoradar-infra) | Infraestrutura | `docker-compose` + 📚 **documentação completa** |

---

## 🏗️ Arquitetura

```
        ┌───────────────┐
        │  Frontend Web │
        └───────┬───────┘
                │ REST / WebSocket
        ┌───────▼───────┐      ┌──────────────┐
        │ API Principal │─────▶│ Autenticação │
        └───┬───────┬───┘      └──────────────┘
            │       │
    ┌───────▼──┐  ┌─▼─────────┐
    │   Geo    │  │ Mensageria│──┬──▶ Histórico
    └──────────┘  │  (Kafka)  │  └──▶ Notificações ──▶ WebSocket ──▶ Frontends
                  └───────────┘
```

📖 **Documentação completa** (requisitos, casos de uso e arquitetura) em [postoradar-infra](https://github.com/PostoRadar/postoradar-infra).

---

## 👥 Equipe

| Membro | Módulos |
|---|---|
| Matheus Guilherme Moreira de Lima | API Principal · Autenticação |
| Pedro Henrique Soares Rossiter | Frontend Web · Notificações |
| Victor Hugo Gomes Couto | Geolocalização · Histórico |

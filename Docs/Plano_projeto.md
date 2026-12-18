# 📱 Plano de Projeto — AutoCare Mobile

**Origem:** `autocar-cli` (Python, CLI) → **App mobile Android + iOS**
**Tecnologia escolhida:** Flutter (Dart)
**Autor:** Diogo Heberth
**Duração estimada:** 8 semanas (1 pessoa, meio período)

---

## 1. Objetivo

Transformar o diário de bordo de terminal em um aplicativo de celular simples, sem anúncios, que permita ao motorista:

- registrar **lavagens, serviços e abastecimentos**;
- ver o **status do carro** com alertas de manutenção;
- receber **dicas baseadas no clima** da sua localização;
- ser **lembrado** por notificação quando uma manutenção estiver próxima.

### Critérios de sucesso
- App publicado na **Google Play** (e, opcionalmente, na App Store).
- Todos os dados salvos **no celular** (funciona offline, exceto o clima).
- Cobertura de testes de **pelo menos 70%** na lógica de negócio.
- CI rodando lint + testes + build a cada push.

---

## 2. Escopo

### ✅ Dentro do escopo (MVP — v1.0)
| # | Funcionalidade | Já existe no CLI? |
|---|---|---|
| F1 | Cadastro do veículo (modelo, placa, km atual) | ❌ |
| F2 | Registrar lavagem (data, local) | ✅ parcial (não salva) |
| F3 | Registrar abastecimento (posto, litros, valor, km) | ✅ parcial (sem litros/km, não salva) |
| F4 | Registrar serviço (óleo, pneu, revisão, outro + km + local) | ❌ (citado no README) |
| F5 | Histórico com listagem e exclusão de registros | ❌ |
| F6 | Painel de status: alerta de revisão (regra ≥ 10.000 km) | ✅ `verificar_necessidade_revisao` |
| F7 | Clima atual + dica (Open-Meteo) usando GPS | ✅ `buscar_clima` / `interpretar_clima` (fixo em Brasília) |
| F8 | Persistência local | ❌ (README cita `.json`, mas não implementado) |

### 🔜 Fora do escopo (versões futuras)
- Notificações agendadas de manutenção (v1.1)
- Gráfico de gastos com combustível / consumo km/l (v1.1)
- Vários veículos por usuário (v1.2)
- Backup na nuvem / login (v2.0)

---

## 3. Arquitetura

```mermaid
flowchart TD
    UI["Telas (Widgets Flutter)"] --> STATE["Gerência de estado (Riverpod)"]
    STATE --> REPO["Repositórios"]
    REPO --> DB["Banco local (Hive / SQLite)"]
    REPO --> API["ClimaService (Open-Meteo)"]
    API --> GPS["Localização (geolocator)"]
    STATE --> RULES["Regras de negócio (revisão, dicas de clima)"]
```

### Estrutura de pastas proposta
```
autocare_mobile/
├── lib/
│   ├── main.dart
│   ├── models/          # Veiculo, Lavagem, Abastecimento, Servico
│   ├── services/        # clima_service.dart, storage_service.dart
│   ├── rules/           # revisao.dart, interpretar_clima.dart
│   ├── providers/       # estado (Riverpod)
│   └── screens/         # home, registrar_*, historico, status
├── test/                # testes unitários e de widget
└── .github/workflows/   # CI
```

### Pacotes principais
| Necessidade | Pacote |
|---|---|
| Estado | `flutter_riverpod` |
| Banco local | `hive` (ou `sqflite`) |
| HTTP (clima) | `http` |
| GPS | `geolocator` |
| Datas/moeda pt-BR | `intl` |
| Notificações (v1.1) | `flutter_local_notifications` |
| Lint | `flutter_lints` |

---

## 4. Modelo de dados

```mermaid
erDiagram
    VEICULO ||--o{ LAVAGEM : possui
    VEICULO ||--o{ ABASTECIMENTO : possui
    VEICULO ||--o{ SERVICO : possui
    VEICULO {
        string id
        string modelo
        string placa
        int kmAtual
        int kmUltimaRevisao
    }
    LAVAGEM {
        string id
        date data
        string local
    }
    ABASTECIMENTO {
        string id
        date data
        string posto
        double litros
        double valor
        int km
    }
    SERVICO {
        string id
        date data
        string tipo
        int km
        string local
    }
```

> [!NOTE]
> A regra atual `km >= 10000` olha a quilometragem **total**. No app ela deve olhar os **km rodados desde a última revisão** (`kmAtual - kmUltimaRevisao`), senão todo carro com mais de 10.000 km ficaria sempre em alerta.

---

## 5. Cronograma (8 semanas)

| Semana | Fase | Entregas |
|---|---|---|
| 1 | **Preparação** | Instalar Flutter SDK + Android Studio; criar projeto; configurar lint e CI; protótipo das telas (papel ou Figma) |
| 2 | **Lógica de negócio** | Portar `verificar_necessidade_revisao` e `interpretar_clima` para Dart com testes (mesmos casos do `pytest`) |
| 3 | **Dados** | Modelos + persistência local (Hive); repositórios com testes |
| 4 | **Telas de registro** | Cadastro do veículo, lavagem, abastecimento e serviço (F1–F4) com validação dos campos |
| 5 | **Histórico e status** | Lista de registros (F5); painel de status com alerta de revisão (F6) |
| 6 | **Clima** | `ClimaService` + GPS + permissões Android/iOS; tratamento offline (F7) |
| 7 | **Qualidade** | Testes de widget; testes em aparelho real; ícone, splash, nome do app; correção de bugs |
| 8 | **Lançamento** | Build assinado (`.aab`); conta Google Play Console; política de privacidade; ficha da loja; teste interno → produção |

```mermaid
flowchart LR
    S1["Sem 1: Preparação"] --> S2["Sem 2: Regras"] --> S3["Sem 3: Dados"] --> S4["Sem 4: Registros"]
    S4 --> S5["Sem 5: Histórico/Status"] --> S6["Sem 6: Clima"] --> S7["Sem 7: Qualidade"] --> S8["Sem 8: Lançamento"]
```

### Marcos
- **M1 (fim sem. 3):** lógica e dados prontos e testados.
- **M2 (fim sem. 6):** MVP funcional completo no emulador.
- **M3 (fim sem. 8):** app publicado na Google Play.

---

## 6. Telas do MVP

1. **Início** — card do veículo, alerta de revisão, clima + dica, botões rápidos.
2. **Registrar Lavagem** — local, data (padrão: hoje).
3. **Registrar Abastecimento** — posto, litros, valor (R$), km.
4. **Registrar Serviço** — tipo, km, local, data.
5. **Histórico** — lista com filtro por tipo, deslizar para excluir.
6. **Configurações** — dados do veículo, km da última revisão.

---

## 7. Qualidade e CI

- **Testes unitários:** regras de revisão e clima (portar os 5 testes de `test_integracao.py` + o de `tests/test_projeto.py`).
- **Testes com mock:** `ClimaService` com `http` mockado (igual ao `MagicMock` atual).
- **Testes de widget:** formulários validam campos vazios/valores inválidos.
- **CI (GitHub Actions):** `flutter analyze` → `flutter test` → `flutter build apk` a cada push/PR.

---

## 8. Custos

| Item | Custo |
|---|---|
| Flutter, Android Studio, VS Code | Grátis |
| API Open-Meteo | Grátis (uso não comercial) |
| Google Play Console | **US$ 25** (pagamento único) |
| Apple Developer (opcional) | **US$ 99/ano** + exige um Mac para gerar o build iOS |

---

## 9. Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Curva de aprendizado de Dart/Flutter | Médio | Semana 1 dedicada a tutoriais; começar pela lógica (parecida com Python) |
| Publicar no iOS sem Mac | Alto | Lançar só Android primeiro; iOS depois via Codemagic/serviço de build na nuvem |
| Usuário nega permissão de GPS | Baixo | Usar uma cidade padrão (Brasília, como hoje) ou deixar escolher |
| Sem internet | Baixo | App funciona offline; só o card de clima mostra aviso |
| Open-Meteo exige licença para uso comercial | Médio | Manter o app gratuito ou contratar o plano comercial se monetizar |
| Rejeição na loja (política de privacidade) | Médio | Publicar política simples explicando que os dados ficam só no aparelho |

---

## 10. Próximos passos imediatos

1. Confirmar a tecnologia (Flutter) e o escopo do MVP.
2. Instalar o Flutter SDK e rodar `flutter doctor`.
3. Criar o projeto `autocare_mobile` (pasta irmã de `autocar-cli` ou dentro do mesmo repositório).
4. Começar a semana 2: portar as regras de negócio com testes.

> [!TIP]
> **Alternativa em Python:** se preferir não aprender Dart, o mesmo plano funciona com **Flet**. As semanas 2 e 6 ficam quase prontas (as funções atuais são reaproveitadas), mas as notificações (v1.1) ficam mais difíceis e o app fica maior.

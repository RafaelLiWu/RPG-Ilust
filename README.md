# ⚔️ RPG-Ilust *(Título Provisório)*

> *Um RPG sombrio de história e progressão PvE em um mundo antigo, selvagem e sem felicidade — onde a magia é proibida e os marginalizados enfrentam a opressão limpa e implacável do **Poder Maior**.*

![Status](https://img.shields.io/badge/status-Estruturação%20%26%20GDD-8B0000?style=for-the-badge)
![Gênero](https://img.shields.io/badge/gênero-Dark%20Fantasy%20RPG%20PvE-2B2D42?style=for-the-badge)
![Protótipo](https://img.shields.io/badge/próxima%20fase-Protótipo%20Jogável-C9A959?style=for-the-badge)

---

## 🌑 Sobre o Jogo

Nos tempos antigos de **RPG-Ilust**, a magia é escassa e criminalizada. Crianças nascidas de pessoas comuns que demonstram qualquer traço arcano são escondidas, sacrificadas ou levadas como objetos de estudo pelo **Poder Maior** — uma elite rica, organizada, limpa e cruel que pune tudo o que escapa ao seu controle.

Você assume o papel de protagonistas marcados por guerra, isolamento, cativeiro ou perseguição, construindo builds baseadas em **7 Origens de Equipamentos**, **Companheiros de Apoio**, **Teia de Skills na Taverna** e **Fusões de Alto Risco na Forja** para sobreviver a sequências de combates PvE 1v1 e desafiar o Poder Maior.

---

## 🩸 Elenco Inicial de Protagonistas

| Protagonista | Estilo de Combate | Diferencial Mecânico |
| :--- | :--- | :--- |
| **A Criatura** | Espada Curta/Média (1 braço apenas) | Sem 2ª mão, escudo ou magia; maestria letal com 1 braço e contra-ataques |
| **A Selvagem** | Armas leves duplas (sem espada longa/escudo) | *Lobo Solitário:* fica mais forte lutando sem Companhia |
| **A Imaculada** | Espadas Longas & Machados Grandes (2M) | Vida altíssima e dano bruto devastador; velocidade e crítico baixos |
| **A Esperança** | Maga oculta de Fogo + Espada Curta | Começo fraco, mas maior crítico, maior árvore de Skills e maior teto de poder |
| **O Mago** | Cajados levitados (sem corpo a corpo) | Ataque mágico alto à distância; baixa velocidade e vida média |
| **A Herança** | Mestra de Sinergias & Companhia | Amplifica todos os bônus de Origem dos itens e atributos dos Companheiros |

---

## ⚙️ Sistemas Principais

- **Menu Inicial Completo:** 3 slots de Save, Configurações (Som, Efeitos, Tela), Coleção/Códice desbloqueável e link do Discord.
- **Forja com 2 Dados:** Fusão de itens idênticos e de mesmo nível até o **Lv10**, com animação de dados girando na tela, alerta inteligente caso o melhor item esteja no slot de sacrifício e feedback visual de sucesso/fracasso.
- **Acampamento & Companhia:** Personagens secundários (com níveis próprios) que apoiam à distância, com painel lateral de inspeção e sinergia amplificada pela **Origem Dominante** dos equipamentos do protagonista.
- **Sistema de 7 Origens (preparado para 200+ itens):** `Estado`, `Esquecido`, `Fogo`, `Gelo`, `Vento`, `Natural` e `Mágico`, com bônus progressivos de conjunto (2 / 4 / 6 peças) e sistema de Raridade.
- **Comércio:** Loja dinâmica por raridade para compra de equipamentos, poções de buff e recrutamento de Companheiros.
- **Taverna:** Teia de Skills permanentes desbloqueadas em ramificações usando **Ouro + Essência**.
- **Dungeon / Floresta (PvE 1v1):** Sequências aleatórias de combate com decisão de **Lutar ou Fugir** entre batalhas, fator sorte + estratégia e tela clássica com o protagonista de costas à esquerda, inimigo à direita e equipamentos na barra inferior central.

---

## 📁 Documentação & Estrutura do Projeto

| Documento | Descrição |
| :--- | :--- |
| [docs/GDD.md](docs/GDD.md) | **Game Design Document completo:** lore, história de *A Criatura*, eixos narrativos, regras e análise matemática |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | **Arquitetura Técnica:** stack recomendada, estrutura de pastas e interfaces de dados para 200+ itens |
| [docs/ASSETS_GUIDE.md](docs/ASSETS_GUIDE.md) | **Guia de Arte & Assets:** paleta visual, convenção de pastas/arquivos e guia para placeholders/Nano Banana |
| [docs/ROADMAP.md](docs/ROADMAP.md) | **Roadmap & Milestones:** planejamento por fases (M0 até M5) |
| [docs/PROMPT_PROTOTIPO.md](docs/PROMPT_PROTOTIPO.md) | **Prompt Mestre Revisado:** instrução pronta para gerar o protótipo jogável em uma nova conversa |
| [CONTRIBUTING.md](CONTRIBUTING.md) | **Logística de Git & Desenvolvimento:** padrão de branches, commits, Issues e Pull Requests |
| [CHANGELOG.md](CHANGELOG.md) | Histórico de versões e marcos do projeto |

---

## 🛠️ Fluxo de Desenvolvimento (Logística)

Este repositório segue logística estruturada de produção de jogos:
1. Toda tarefa de mecânica, lore, balanceamento ou arte é rastreada nas [**Issues**](https://github.com/RafaelLiWu/RPG-Ilust/issues) e vinculada a uma [**Milestone**](https://github.com/RafaelLiWu/RPG-Ilust/milestones).
2. Alterações são desenvolvidas em branches dedicadas (`feat/*`, `art/*`, `docs/*`, `fix/*`) seguindo [CONTRIBUTING.md](CONTRIBUTING.md).
3. As pastas em `assets/` já estão padronizadas para receber ícones e sprites finais sem precisar reescrever o código do jogo.

---

> *Nota: O nome `RPG-Ilust` é provisório e será renomeado conforme a identidade definitiva da obra for escolhida.*

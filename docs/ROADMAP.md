# 🗺️ Roadmap & Logística de Produção — RPG-Ilust

Este documento organiza o desenvolvimento do jogo em **Milestones** claras, garantindo progresso incremental, testável e sem retrabalho.

---

## Visão Geral das Fases

| Milestone | Nome | Escopo Principal | Status |
| :--- | :--- | :--- | :--- |
| **M0** | **Estruturação & GDD** | Reformulação da história, regras, arquitetura, repositório GitHub, templates, Issues e Prompt Mestre | ✅ Concluído |
| **M1** | **Fundação, Menu & Saves** | Setup do projeto, Página Inicial (3 slots de save), Configurações (Som/Efeitos/Tela), Seleção de Protagonista (6 personagens), Discord | 🔜 Próximo (Protótipo) |
| **M2** | **Hub & Sistemas de Progressão** | Forja com animação de 2 dados e detector do melhor item, Comércio por raridade, Acampamento com aba lateral de Companhia & Origem Dominante, Taverna com Teia de 8–10 Skills | ⏳ Planejado |
| **M3** | **Combate 1v1 & Dungeon/Floresta** | Arena com layout exato (protagonista de costas, inimigo à direita, equipamentos centralizados embaixo), sequência de inimigos aleatórios com opção Fugir/Lutar, efeitos das 7 Origens e poções | ⏳ Planejado |
| **M4** | **Coleção, Áudio, Efeitos & Placeholders** | Tela de Coleção/Códice, efeitos visuais (partículas de Fogo/Gelo/Forja), SFX procedurais/áudio, integração de ícones placeholders (Nano Banana) | ⏳ Planejado |
| **M5** | **Substituição de Artes & Expansão Completa** | Troca dos placeholders pelas artes definitivas do criador, catálogo completo de **200+ itens**, eventos narrativos dos 3 Eixos da História e novos protagonistas | ⏳ Futuro |

---

## Logística Obrigatória de Desenvolvimento

1. **Uma Issue por entrega:** Toda mecânica, personagem, ajuste de balanceamento ou lote de arte nasce como uma **Issue** no GitHub antes de ir para código.
2. **Branches isoladas:** Nunca desenvolver funcionalidades direto na `main`; usar branches como `feat/forja-dados`, `feat/combate-1v1`, `art/icones-armas`, `docs/lore-eixo-1`.
3. **Playtest a cada Milestone:** Ao final de cada marco, testar todos os 6 protagonistas (especialmente restrições de *A Criatura*, *A Selvagem* e *O Mago*) e registrar ajustes na label `type:balance`.
4. **Versionamento Semântico (SemVer):**
   - `v0.1.0-alpha` — Protótipo jogável básico (M1–M3).
   - `v0.2.0-alpha` — Protótipo com efeitos, áudio e Coleção (M4).
   - `v0.5.0-beta` — Artes definitivas + expansão de conteúdo e história (M5).
   - `v1.0.0` — Lançamento completo.

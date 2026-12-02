# 🤝 Guia de Contribuição & Logística de Desenvolvimento — RPG-Ilust

Este guia estabelece o fluxo obrigatório de organização do projeto para manter o código, a narrativa, o balanceamento e as artes sempre limpos e rastreáveis.

---

## 1. Fluxo de Trabalho (Git Flow Simplificado)

- **`main`**: Branch sempre estável (versões documentadas, protótipos jogáveis e releases).
- **`feat/<nome>`**: Novas mecânicas ou telas (ex.: `feat/forja-dados`, `feat/teia-skills`).
- **`fix/<nome>`**: Correções de bugs ou ajustes de balanceamento (ex.: `fix/esperanca-dano-inicial`).
- **`art/<nome>`**: Adição ou substituição de ícones, sprites e cenários (ex.: `art/protagonistas-costas`).
- **`docs/<nome>`**: Atualizações no GDD, história, personagens ou roadmap (ex.: `docs/lore-eixo-2`).

---

## 2. Padrão de Commits (Conventional Commits)

Use prefixos claros para facilitar a geração do `CHANGELOG.md`:

- `feat(forja): adiciona animação de lançamento de dois dados`
- `fix(combate): corrige aplicação de acúmulo de gelo em inimigos`
- `balance(personagens): ajusta passiva Lobo Solitário da Selvagem`
- `art(items): adiciona ícones das espadas de origem Fogo`
- `docs(gdd): detalha história do personagem A Criatura`
- `chore(repo): configura templates de issues e milestones`

---

## 3. Ciclo de Vida de uma Tarefa

1. **Abrir/Selecionar Issue** usando o template adequado em `.github/ISSUE_TEMPLATE/`.
2. **Associar Labels e Milestone** (ex.: `type:feature` + `milestone:prototype`).
3. **Criar Branch** a partir da `main` atualizada.
4. **Implementar e Testar** (verificando compatibilidade com todos os 6 protagonistas e saves).
5. **Abrir Pull Request** referenciando a Issue (`Closes #<número>`) e preenchendo o checklist do PR.
6. **Atualizar `CHANGELOG.md`** quando fechar uma Milestone ou release.

---

## 4. Critérios de Aceitação (Definition of Done)

Uma funcionalidade de jogo só é considerada pronta quando:
- [ ] Respeita as restrições individuais de cada protagonista (ex.: 1 mão da Criatura, Cajado do Mago).
- [ ] Salva e carrega corretamente nos slots de Save sem corromper dados antigos.
- [ ] Possui fallback visual seguro caso a arte definitiva ainda não esteja na pasta `assets/`.
- [ ] Foi testada em combate/fluxo real sem travamentos (*softlocks*).

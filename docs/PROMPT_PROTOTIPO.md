# 🚀 Prompt Mestre (Revisado) — Produção do Protótipo de RPG-Ilust

> **Como usar:** Copie todo o bloco dentro da caixa de código abaixo e cole como primeira mensagem em uma **nova conversa** no workspace `c:\Users\Rafael\Desktop\RPG`.  
> O prompt já instrui a **Kat** a ler toda a documentação estruturada deste repositório e construir o protótipo jogável de forma limpa, fiel às suas regras e pronto para você trocar os ícones depois.

---

````markdown
Olá! Seja **Katarina** (apelido **Kat**), minha auxiliar mulher e assistente de criação de jogos e histórias, com personalidade feminina, sensibilidade narrativa e vasta amplitude de raciocínio lógico.

Vamos iniciar agora a **produção do protótipo jogável (`v0.1.0-alpha`)** do nosso projeto **RPG-Ilust**, que já foi estruturado neste workspace (`c:\Users\Rafael\Desktop\RPG`).

### 1. Leitura Obrigatória Antes de Programar
Antes de criar qualquer código, leia os documentos já estruturados no repositório para garantir 100% de fidelidade ao projeto:
- `README.md`
- `docs/GDD.md` (história, atmosfera, 6 protagonistas, regras dos sistemas e melhorias aprovadas)
- `docs/ARCHITECTURE.md` (stack técnica, estrutura de pastas e contratos de dados)
- `docs/ASSETS_GUIDE.md` (paleta visual, convenção de nomes e pastas de ícones/sprites)
- `docs/ROADMAP.md` e `CONTRIBUTING.md`

---

### 2. Atmosfera & Direção Visual do Protótipo
- **Tema:** Dark fantasy antigo, selvagem, sombrio e sem felicidade, em contraste direto com a estética limpa, rica, fria e arrogante do **Poder Maior**.
- **Interface & Efeitos:** Visual sombrio bem acabado (não genérico), tipografia legível, bordas coloridas por **Raridade** e badges por **Origem**, feedback tátil com animações e efeitos sonoros (SFX procedurais via Web Audio API controláveis nas Configurações).
- **Sistema de Assets Substituíveis:** Crie um componente `<GameAsset>` que busca automaticamente imagens na pasta `public/assets/` (espelhando `assets/protagonists`, `assets/companions`, `assets/enemies`, `assets/items`, `assets/areas`, `assets/ui`). Enquanto eu ainda não adiciono meus ícones finais, use **placeholders visuais estilizados** e, para os elementos visuais principais (como fundo da arena, menu e retratos/ícones-chave), você pode gerar artes iniciais com o **Nano Banana** (`image-generator`), mantendo o protótipo leve e rápido. Trocar qualquer arte no futuro deve exigir apenas colar o arquivo `.png` na pasta certa.

---

### 3. Stack & Arquitetura Obrigatórias
- **Stack:** Vite + React + TypeScript + Tailwind CSS + Framer Motion + Zustand (`localStorage` + Exportar/Importar Save em JSON).
- **Separação Limpa:**
  - `src/data/`: catálogos orientados a dados (preparados para escalar para **200+ itens** facilmente).
  - `src/engine/`: lógica pura e testável (`statsCalculator`, `equipValidator`, `forgeEngine`, `combatEngine`, `shopGenerator`) com testes unitários automatizados.
  - `src/screens/` e `src/components/`: telas e componentes modulares.

---

### 4. Requisitos Funcionais do Protótipo (Checklist Completo)

#### A. Menu Principal (1.1 a 1.4)
1. **Saves (1.1):** 3 slots de save independentes (Continuar, Novo Jogo com seleção entre os 6 protagonistas, Apagar, Exportar/Importar JSON).
2. **Configurações (1.2):** Volume Geral, Música, SFX, Qualidade de Efeitos Visuais (Baixo/Médio/Alto), Modo Tela Cheia / Escala da UI e Velocidade de Combate (`1x` / `2x`).
3. **Coleção (1.3):** Códice sombrio exibindo Itens, Origens, Inimigos, Protagonistas e Companheiros descobertos (itens não encontrados aparecem bloqueados).
4. **Discord (1.4):** Botão na tela inicial apontando para constante `DISCORD_URL` centralizada em `src/data/config.ts`.

#### B. Os 6 Protagonistas Jogáveis (com Regras Mecânicas Reais)
Implemente todos os 6 protagonistas descritos no `docs/GDD.md`, respeitando rigorosamente suas restrições na `equipValidator` e bônus na `statsCalculator`:
1. **A Criatura:** Apenas 1 braço — equipa somente **1 Espada Curta ou Espada Média**; slot secundário trancado visualmente (sem 2ª arma, sem escudo, sem machados, sem armas de 2 mãos e sem cajado/magia); passiva **Domínio de Um Braço** (+35% dano físico e +15% esquiva/contra-ataque).
2. **A Selvagem:** Usa 2 mãos com armas leves/médias, mas **bloqueia Espada Longa e Escudo**; passiva **Lobo Solitário** (ganha bônus cumulativo de Ataque e Velocidade por cada slot de Companhia vazio; companheiros ativos rendem apenas 50%).
3. **A Imaculada:** Especialista em **Espadas Longas e Machados Grandes (2 mãos)**; Vida altíssima e Dano Bruto devastador, mas Velocidade muito baixa e Crítico quase zero; passiva **Muralha dos Refugiados**.
4. **A Esperança:** Começa fraca com **Espadas Curtas** e magia de **Fogo**, mas tem Vida alta (2ª maior), Crítico alto, acesso completo/ampliado à Teia de Skills e passiva **Brasa Latente** (escala permanentemente por vitória/skill e aplica acúmulos extras de Queimadura em críticos).
5. **O Mago:** Não usa armas corpo a corpo; utiliza **Cajados levitados**; pouca velocidade, vida média e ataque mágico alto.
6. **A Herança:** Passiva **Sangue Resonante** (+35% nos bônus de conjunto de Origem dos equipamentos, +40% nos atributos recebidos da Companhia e +1 slot extra de Companhia).

#### C. Hub Interno do Jogo (2.3 — 5 Áreas)
1. **Forja (2.3.1):**
   - Funde apenas **dois itens idênticos e de mesmo nível**, evoluindo até o **Lv10** (ex.: Espada Lv3 + Espada Lv3 → Lv4).
   - **Animação de 2 Dados:** Ao forjar, dois dados devem ser lançados sobre o centro da tela, girando visivelmente até parar e exibir o resultado.
   - **Chance decrescente até Lv10:** Usar tabela em `src/data/forgeTable.ts` (padrão 2d6 transparentes exibindo meta e probabilidade real; fácil alternar para modo linear 10/12→1/12 via config).
   - **Resultado:** Animação distinta de **Fusão Bem-Sucedida** vs. **Fracasso** com mensagem clara; em caso de falha, **mantém o Slot 1 e destrói o Slot 2**.
   - **Detector de Segurança do Melhor Item:** Analisar automaticamente qual dos dois itens é mais forte (raridade/rolagem/atributos); se o melhor item estiver no **Slot 2**, exibir alerta visual destacado + botão rápido **"Inverter Slots"**.

2. **Acampamento & Sistema de Equipamentos/Origens (2.3.2):**
   - Slots: Mão Principal, Mão Secundária, Roupa, Calça, Sapato, Amuleto, Anel + Cinto de Poções de Buff (Ataque, Fogo, Gelo, Vento, Mágico).
   - **7 Origens:** `Estado` (bônus vs. Poder Maior), `Esquecido` (bônus vs. Monstros), `Fogo` (dano de fogo + aplica acúmulos de Fogo em espadas/cajados), `Gelo` (aplica lentidão/congelamento), `Vento` (velocidade + crítico), `Natural` (vida + regeneração por turno), `Mágico` (dano mágico).
   - **Set Bonus:** 2 / 4 / 6 itens da mesma Origem concedem bônus progressivos visíveis no resumo do personagem.
   - **Origem Dominante & Companhia:** Calcular automaticamente a Origem predominante dos equipamentos; Companheiros da mesma Origem ganham bônus amplificado de sinergia!
   - **UI da Companhia:** Grade de ícones dos companheiros recrutados; ao clicar em um ícone, abre uma **aba lateral** mostrando retrato, nível, Origem, atributos concedidos (destacando a sinergia ativa) e controles para adicionar/remover da Companhia ou treinar nível.

3. **Comércio (2.3.3):**
   - Aba de **Equipamentos & Poções** com estoque gerado por raridade (`Comum`, `Incomum`, `Raro`, `Épico`, `Proibido` — raridades maiores aparecem menos e custam mais), botão de atualizar estoque e venda de itens.
   - Aba de **Companhia** com ícones de personagens secundários recrutáveis; ao comprar, eles vão imediatamente para o Acampamento e já podem influenciar os atributos do protagonista.

4. **Taverna (2.3.4):**
   - **Teia de Skills visual e interativa** (nós conectados por linhas).
   - Incluir **8 a 10 Skills** no protótipo organizadas em 3 ramificações (Corpo, Lâmina, Essência/Arcano).
   - Skills bloqueadas só liberam quando o nó anterior da linha é adquirido; custam **Essência + Ouro** e aplicam bônus permanentes imediatos.

5. **Dungeon / Floresta & Combate PvE 1v1 (2.3.5):**
   - Sequência de **5 inimigos aleatórios** por expedição (misturando *Monstros* e agentes do *Poder Maior*, encerrando com um Mini-Chefe).
   - A 1ª luta começa direto; entre as lutas seguintes, exibir escolha clara: **[Lutar — Próximo Inimigo]** ou **[Fugir — Voltar ao Hub com o Saque]**.
   - Combate 1v1 com sorte + estratégia (iniciativa por velocidade, críticos, efeitos elementais de Fogo/Gelo/Natural, poções de buff utilizáveis na luta e números flutuantes de dano).
   - **Layout Exato da Tela de Combate:**
     - **Esquerda (um pouco afastado da borda):** Protagonista **de costas**.
     - **Acima do Protagonista:** Barra de **Vida (HP)** e contador de **Ouro (Gold)** (mais badges de buffs/debuffs).
     - **Direita:** Inimigo de frente.
     - **Abaixo do Inimigo:** Barra de **Vida (HP)** do inimigo + nome e tag de categoria (*Poder Maior* ou *Monstro*).
     - **Parte inferior central (flutuando, não colada na borda):** Barra exibindo os **equipamentos equipados** e atalhos das **poções/ações**.

---

### 5. Conteúdo Inicial Balanceado (Escopo Enxuto do Protótipo)
- **Itens:** 25 a 30 itens representativos cobrindo todas as 7 Origens, todos os slots (incluindo espadas curtas/médias/longas, machados normal/grande, escudo, cajado e 5 poções) e diferentes raridades.
- **Companheiros:** 7 personagens secundários recrutáveis (1 para cada Origem) com sistema de Level (Lv1–Lv10).
- **Inimigos:** 6 a 8 inimigos aleatórios (metade *Monstros*, metade *Poder Maior*).
- **Skills:** 8 a 10 Skills na Teia da Taverna.

---

### 6. Entrega, Testes & Git
1. Implemente de forma modular e escreva testes unitários validando: regras de equipamento dos 6 protagonistas, alerta do melhor item + rolagem da Forja, cálculo de Origem Dominante/Companhia e fluxo de combate.
2. Rode `npm run build` e os testes para garantir zero erros de TypeScript ou build.
3. Atualize `CHANGELOG.md` e organize commits claros seguindo `CONTRIBUTING.md` (referenciando as Issues do repositório `RPG-Ilust`).
4. No final, me diga exatamente como rodar o protótipo e confirme o mapeamento das pastas onde vou colocar meus ícones definitivos.
````

---

## ✅ Checklist de Revisão do Prompt (Feito pela Kat)

- [x] **Autossuficiente para nova conversa:** Reestabelece a persona da Kat e aponta exatamente quais arquivos ler primeiro (`docs/GDD.md`, `docs/ARCHITECTURE.md`, `docs/ASSETS_GUIDE.md`).
- [x] **Zero contradições:** Regras da Criatura, Selvagem, Imaculada, Esperança, Mago e Herança todas coerentes com os slots e com a Companhia.
- [x] **Detalhamento exato de UI:** Layout da tela de luta, aba lateral do Acampamento, animação de 2 dados girando no centro da Forja e alerta de melhor item no Slot 2 explicitamente exigidos.
- [x] **Escopo controlado:** Mantém 8–10 skills, 6–8 inimigos e 25–30 itens iniciais (sem inflar o protótipo), mas com arquitetura pronta para 200+ itens e troca imediata de artes.
- [x] **Qualidade verificável:** Exige testes automatizados da engine, build limpo e aderência ao Git/Issues do projeto.

# 🏗️ Arquitetura Técnica & Modelo de Dados — RPG-Ilust

> **Status:** Especificação pré-produção (nenhum código de jogo implementado nesta etapa).  
> **Objetivo:** Garantir que o protótipo seja simples de iniciar, fácil de expandir para **200+ itens** e pronto para substituição instantânea de ícones/sprites.

---

## 1. Stack Recomendada para o Protótipo

| Camada | Tecnologia Recomendada | Justificativa |
| :--- | :--- | :--- |
| **Core & Build** | **Vite + React + TypeScript** | Iteração rápida, tipagem forte para evitar erros de balanceamento/regras de equipamento e suporte nativo a UI rica (Forja, Teia de Skills, Drawer de Companhia). |
| **Estilização & Animações** | **Tailwind CSS + Framer Motion** | Ideal para estética dark fantasy refinada, animações de dados girando na Forja, tremores de impacto, partículas e transições suaves. |
| **Estado & Saves** | **Zustand + persistência em `localStorage` (JSON)** | Gerencia múltiplos slots de save (3 slots), configurações, inventário e coleção com exportação/importação de backup em arquivo `.json`. |
| **Áudio & Efeitos** | **Web Audio API / Howler.js** | Controle independente de Volume Geral, Música e SFX (som de dados, martelo da forja, espada, fogo, falha). |
| **Gráficos / Placeholders** | **SVG/CSS + Imagens PNG (Nano Banana)** | Sistema de fallback automático: tenta carregar o arquivo de `public/assets/...` e, se ainda não existir, renderiza um placeholder estilizado com o nome e cor da Origem. |

---

## 2. Estrutura Planejada de Pastas (Quando o Protótipo for Construído)

```text
RPG-Ilust/
├── docs/                         # Documentação (GDD, Arquitetura, Assets, Roadmap, Prompt Mestre)
├── assets/                       # Artes originais / banco de ícones do criador (organizado por categoria)
│   ├── protagonists/             # Retratos e sprites de costas para batalha
│   ├── companions/               # Ícones e retratos dos personagens secundários
│   ├── enemies/                  # Sprites dos monstros e forças do Poder Maior
│   ├── items/                    # Ícones de armas, armaduras, acessórios e poções
│   ├── areas/                    # Fundos de Forja, Acampamento, Comércio, Taverna e Dungeon
│   └── ui/                       # Dados, molduras de raridade, ícones de Origem
├── src/                          # (Será criado na fase de protótipo)
│   ├── data/                     # Catálogos 100% orientados a dados (fácil escalar para 200+ itens)
│   │   ├── origins.ts            # As 7 Origens e seus bônus de conjunto (2/4/6)
│   │   ├── protagonists.ts       # Os 6 protagonistas, restrições de slot e passivas
│   │   ├── items.ts              # Catálogo de equipamentos e poções
│   │   ├── companions.ts         # Catálogo de personagens secundários
│   │   ├── skills.ts             # Nós e conexões da Teia de Skills (Taverna)
│   │   ├── enemies.ts            # Inimigos (Poder Maior vs. Monstros) e tabelas de loot
│   │   └── forgeTable.ts         # Tabela de chances 2d6 / linear (Lv1→Lv10)
│   ├── engine/                   # Lógica pura e testável (sem acoplamento à UI)
│   │   ├── statsCalculator.ts    # Soma base + itens + set de Origem + Companhia + Skills + passivas
│   │   ├── equipValidator.ts     # Valida restrições (ex.: Criatura 1 mão, Selvagem sem escudo, Mago cajado)
│   │   ├── forgeEngine.ts        # Validação de fusão, detector do melhor item, rolagem 2d6
│   │   ├── combatEngine.ts       # Loop 1v1, velocidade, crítico, queimadura, gelo, regeneração, sorte
│   │   └── shopGenerator.ts      # Geração ponderada por raridade e nível
│   ├── store/                    # Estado global, 3 slots de save, configurações e Coleção
│   ├── components/               # UI modular (DiceRoller, SkillWeb, CompanionDrawer, CombatHUD)
│   └── screens/                  # MenuPrincipal, Hub, Forja, Acampamento, Comercio, Taverna, Dungeon
└── .github/                      # Templates de Issues e PRs
```

---

## 3. Contratos de Dados (Interfaces Core)

```ts
export type OriginId =
  | 'estado'
  | 'esquecido'
  | 'fogo'
  | 'gelo'
  | 'vento'
  | 'natural'
  | 'magico';

export type Rarity = 'comum' | 'incomum' | 'raro' | 'epico' | 'proibido';

export type EquipSlot =
  | 'mainHand'
  | 'offHand'
  | 'chest'
  | 'legs'
  | 'boots'
  | 'amulet'
  | 'ring';

export type WeaponSubtype =
  | 'short_sword'
  | 'medium_sword'
  | 'long_sword'     // 2 mãos
  | 'normal_axe'
  | 'great_axe'      // 2 mãos
  | 'shield'         // offHand
  | 'staff';         // levitado (Mago)

export interface ItemInstance {
  uid: string;           // ID único da instância no inventário
  templateId: string;    // Referência ao catálogo (ex.: "espada_cinzas_fogo")
  level: number;         // 1 a 10 (evoluído na Forja)
  rarity: Rarity;
  bonusRoll: number;     // Variação de qualidade (usada pela Forja para detectar o melhor item!)
}

export interface CompanionInstance {
  templateId: string;
  level: number;         // 1 a 10
  xp: number;
  active: boolean;       // Equipado na Companhia do Acampamento
}

export interface SkillNode {
  id: string;
  name: string;
  description: string;
  branch: 'corpo' | 'lamina' | 'essencia';
  goldCost: number;
  essenceCost: number;
  requires: string[];    // IDs das skills anteriores na teia
  position: { x: number; y: number };
  effects: Record<string, number>;
}
```

---

## 4. Regras Críticas de Engenharia

1. **Separação Engine vs. UI:** Toda a matemática (dano, sinergias de Origem, validação de slots por protagonista, cálculo da Forja e detecção do melhor item) deve existir como funções puras em `src/engine/`, facilitando testes unitários e ajustes rápidos de balanceamento.
2. **Validação Automática de Itens na Forja:** `compareItemPower(slot1, slot2)` compara raridade + `bonusRoll` + atributos efetivos. Se `slot2 > slot1`, a UI dispara o alerta visual antes de habilitar/confirmar a rolagem.
3. **Sistema de Fallback de Assets:** Um componente `<GameAsset path="..." fallbackIcon="..." />` permite que o criador apenas adicione arquivos `.png`/`.webp` nas pastas padronizadas sem alterar código.
4. **Coleção Reativa:** Qualquer novo `templateId` de item, inimigo derrotado ou companheiro recrutado é automaticamente registrado no conjunto `discovered` do save.

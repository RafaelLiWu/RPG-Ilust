# 🎨 Guia de Direção de Arte & Manifesto de Assets — RPG-Ilust

Este documento padroniza todas as pastas, nomes de arquivos e estética visual para que o criador possa **substituir placeholders por artes definitivas (ou geradas via Nano Banana)** a qualquer momento, sem quebrar o jogo.

---

## 1. Direção Visual & Paleta

O jogo vive do **contraste visual brutal** entre dois mundos:

| Tema | Paleta de Cores | Referências Visuais |
| :--- | :--- | :--- |
| **O Mundo Selvagem & Os Protagonistas** | Preto carvão (`#0E0E11`), cinza fuligem (`#1C1D22`), marrom terra/ferrugem (`#5C3A21`), sangue seco (`#7A1C1C`), musgo morto (`#3A4A38`) | Texturas gastas, cicatrizes, névoa baixa, iluminação de tocha/brasa, traço áspero e melancólico |
| **O Poder Maior (Inimigos / Elite)** | Mármore frio (`#E8E6E1`), prata cirúrgica (`#B8C0CC`), ouro pálido (`#C9A959`), azul inquisitorial (`#1F2A44`) | Armaduras impecáveis, simetria fria, tecidos limpos e frios, máscaras sem emoção |

### Cores das 7 Origens (para bordas, badges e partículas)
- **Estado:** `#D4AF37` (Ouro pálido / Mármore)
- **Esquecido:** `#6B5B95` (Roxo sombrio / Ossos)
- **Fogo:** `#E25822` (Brasa viva)
- **Gelo:** `#5BC0EB` (Cristal gélido)
- **Vento:** `#7ED9A4` (Verde-névoa cortante)
- **Natural:** `#4F8A4B` (Raiz e seiva antiga)
- **Mágico:** `#A855F7` (Arcano proibido)

---

## 2. Convenção de Pastas e Nomes de Arquivos

Quando você criar ou importar suas artes finais, salve-as exatamente nestes caminhos (formato `.png` ou `.webp` com fundo transparente para personagens/itens):

| Categoria | Pasta | Padrão de Nome | Resolução Sugerida |
| :--- | :--- | :--- | :--- |
| **Protagonistas (Retrato)** | `assets/protagonists/` | `<id>_portrait.png` (ex.: `criatura_portrait.png`) | `512×512` |
| **Protagonistas (De Costas — Combate)** | `assets/protagonists/` | `<id>_back.png` (ex.: `criatura_back.png`) | `512×512` (fundo transparente) |
| **Companheiros (Secundários)** | `assets/companions/` | `<id>.png` | `256×256` |
| **Inimigos (Monstros & Poder Maior)** | `assets/enemies/` | `<id>.png` | `512×512` (fundo transparente) |
| **Equipamentos & Poções** | `assets/items/` | `<templateId>.png` | `128×128` ou `256×256` |
| **Fundos de Áreas (Hub & Batalha)** | `assets/areas/` | `bg_menu.png`, `bg_hub.png`, `bg_forja.png`, `bg_acampamento.png`, `bg_comercio.png`, `bg_taverna.png`, `bg_floresta.png` | `1920×1080` (16:9) |
| **Elementos de UI** | `assets/ui/` | `dice_1.png`..`dice_6.png`, `origin_<id>.png` | `128×128` |

---

## 3. Lista Inicial de Assets para o Protótipo (Placeholders / Nano Banana)

Para validar o protótipo rapidamente antes de produzir as artes definitivas, basta gerar ou usar placeholders para:
- **6 Protagonistas** (`criatura`, `selvagem`, `imaculada`, `esperanca`, `mago`, `heranca`) — retrato + vista de costas.
- **6 a 8 Inimigos Aleatórios:**
  - *Monstros (Esquecidos):* Cão das Fendas, Sombra Rastejante, Besta do Brejo, Guardião de Ossos.
  - *Poder Maior (Estado):* Recruta da Guarda Alva, Coletor do Selo, Erudito Inquisidor, Capitão Impecável *(Mini-Chefe)*.
- **5 a 7 Companheiros Secundários** (1 representativo de cada Origem principal).
- **20 a 30 Itens Iniciais** (cobrindo espadas curtas/médias/longas, machados, escudo, cajado, roupas, calças, sapatos, amuletos, anéis e 5 poções de buff).
- **5 Cenários Base:** Menu Sombrio, Forja, Acampamento/Hub, Taverna/Comércio e Floresta Selvagem (Arena de Luta).

### Dica de Estilo para Geração com Nano Banana
> *"Dark fantasy medieval illustration, grim and bleak ancient world, painterly oil texture, moody low-key lighting, desaturated charcoal and rust tones, no text, transparent background (for sprites/icons)."*

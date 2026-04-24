# RX Nation — Assets

CDN público de assets estáticos do app **RX Nation**. Servido via [jsDelivr](https://www.jsdelivr.com/).

## O que vive aqui

```
badges/
├── bonus/           # Diamante
├── carga/           # PR em movimento específico (squat, deadlift, clean, snatch, front squat)
├── consistencia/    # Streak diário, semana forte, mês consistente, retorno ao jogo
├── desafios/        # Missões, semanas perfeitas, desafios externos, volta por cima
├── engajamento/     # Posts, reações, comentários, presença no app
├── jornada/         # Marcos temporais (primeiro passo, 1 ano de casca, etc.)
├── performance/     # PRs em geral (contagem, categorias, cadência)
├── ranking/         # Liga, top3, líder do box, caçador
└── volume/          # Check-ins, WODs oficiais, treino livre
```

Cada badge tem **3 tiers** (bronze / prata / ouro) e **3 densidades** (`@1x` = 96px, `@2x` = 192px, `@3x` = 288px).
Formato: **WebP com alpha**, qualidade 82, `< 40 KB` por arquivo.

Total: **342 WebPs** (114 badges × 3 densidades), **~2.7 MB**.

## Como consumir

URL padrão jsDelivr:

```
https://cdn.jsdelivr.net/gh/faelsmg/rx-nation-assets@main/badges/<categoria>/<codigo>@<densidade>.webp
```

Exemplos:

```
https://cdn.jsdelivr.net/gh/faelsmg/rx-nation-assets@main/badges/carga/carga_rei_do_agacho_ouro@2x.webp
https://cdn.jsdelivr.net/gh/faelsmg/rx-nation-assets@main/badges/consistencia/consistencia_diaria_bronze@1x.webp
```

### Versionamento

jsDelivr cacheia agressivamente. Pra invalidar:

- **Substitui `@main` por `@<commit-sha>`** (pin específico, nunca muda).
- Ou substitui por `@v1`, `@v2` (tags imutáveis criadas com `git tag`).

Pra badges V1, o app vai referenciar `@main`. Próximas iterações (V2, V3) devem virar tags pra não quebrar clients antigos.

## Pipeline de geração

As WebPs deste repo são geradas automaticamente pelo script
[`scripts/optimize-badge-assets.ts`](https://github.com/faelsmg/rx-nation/blob/main/scripts/optimize-badge-assets.ts)
no repo principal [`rx-nation`](https://github.com/faelsmg/rx-nation).

Manifesto completo com URLs por badge: [`scripts/badges-catalog.json`](https://github.com/faelsmg/rx-nation/blob/main/scripts/badges-catalog.json).

## Regenerar

No repo principal `rx-nation`, com as PNGs originais em `C:\rx-nation\Badges`:

```bash
pnpm tsx scripts/optimize-badge-assets.ts
# Saída em assets-output/badges/
# Catálogo em scripts/badges-catalog.json
```

Depois, copiar `assets-output/badges/*` pra este repo e commit.

## Licença

Arte proprietária do RX Nation. Este repo é público apenas pra viabilizar distribuição via jsDelivr no app oficial. Não é permitido usar as artes fora do contexto do RX Nation sem autorização.

Código do pipeline de otimização: MIT (vive em `rx-nation/scripts/`).

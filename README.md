# trio-skills

[![trio-skills](guia/assets/banner.jpg)](https://inematds.github.io/trio-skills/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O trio-skills junta num sÃ³ lugar os trÃªs pacotes de skills mais usados para agentes de programaÃ§Ã£o: o do Addy Osmani, o do Matt Pocock e o pstack da Lauren Tan. Uma skill Ã© um arquivo de instruÃ§Ãµes que ensina o agente (Claude Code, Codex, Cursor) a trabalhar de um jeito. O projeto serve para quem programa com agentes e quer usar essas skills sem instalar tudo de uma vez. Ele cataloga as 97 skills por etapa do trabalho, mostra quais tÃªm o mesmo nome e instala um perfil leve, mÃ©dio ou pesado. Para usar, basta Git e Python 3.

Os trÃªs pacotes de skills de engenharia mais usados com agentes de IA, **clonados, organizados e prontos para instalar por perfil**:

| pacote | autor | skills | foco | pasta |
|---|---|---|---|---|
| agent-skills | Addy Osmani | 25 + 9 comandos + 4 revisores | o ciclo completo: definir â†’ planejar â†’ construir â†’ verificar â†’ revisar â†’ publicar | `pacotes/addy-agent-skills` |
| skills | Matt Pocock | 38 | alinhar antes de construir (grill-me, to-spec, tdd, diagnosing-bugs) | `pacotes/pocock-skills` |
| pstack | Lauren Tan (poteto) | 34 (20 de princÃ­pio) | provar que funciona; plugin do Cursor com o roteador poteto-mode | `pacotes/pstack` |

Guia completo (PT/EN/ES): **https://inematds.github.io/trio-skills/guia/**

â–¶ï¸ **VÃ­deo tÃ©cnico (passo a passo, 4 min 36):** https://www.youtube.com/watch?v=QiKrfsTcRi0

## Por que este projeto

Instalar os trÃªs inteiros em todo projeto Ã© o erro mais comum: skill demais ocupa contexto, dispara sem vocÃª querer e **nomes repetidos colidem** (o agente escolhe uma e vocÃª nÃ£o sabe qual). Aqui vocÃª:

1. **LÃª** os trÃªs pacotes lado a lado, com a versÃ£o e a licenÃ§a de cada um (`pacotes/*/FONTE.md`).
2. **Consulta o catÃ¡logo** das 97 skills por etapa (`catalogo/CATALOGO.md`).
3. **VÃª os conflitos** de nome, inclusive com o que jÃ¡ estÃ¡ instalado na sua mÃ¡quina.
4. **Instala por perfil** â€” a cerimÃ´nia acompanha o risco.

## Uso rÃ¡pido

```bash
git clone https://github.com/inematds/trio-skills && cd trio-skills

python3 scripts/catalogo.py                    # gera catalogo/CATALOGO.md e catalogo.json
python3 scripts/conflitos.py --instaladas      # nomes repetidos: pacotes Ã— sua mÃ¡quina

scripts/instalar.sh --perfil leve --destino ./.claude/skills --dry-run   # veja antes
scripts/instalar.sh --perfil leve --destino ./.claude/skills             # instale
```

| perfil | quando | o que entra |
|---|---|---|
| `leve` | ajuste pequeno, tela, protÃ³tipo | grill-me + grilling + tdd (Pocock) |
| `medio` | recurso novo | grill-me + spec, planejamento, implementaÃ§Ã£o incremental, TDD e revisÃ£o do Addy + comandos /spec /plan /build /review |
| `pesado` | produÃ§Ã£o, seguranÃ§a, algo irreversÃ­vel | as 25 do Addy + 9 comandos + 4 revisores + grill-me |
| `pstack` | Cursor | sÃ³ explica: `/add-plugin pstack` no Cursor (ele depende do roteador e dos 20 princÃ­pios juntos) |

`--destino` Ã© a pasta de skills do agente: `./.claude/skills` (sÃ³ este projeto) ou `~/.claude/skills` (todos os seus projetos no Claude Code).

## O que o instalador resolve

- **Checklists do Addy:** as skills dele apontam para `../../references/`. Instalar uma skill avulsa (inclusive pelo `npx skills add --skill`) perde essa pasta; aqui ela vai para `<destino>/../references`, e os links funcionam.
- **Comandos fora do plugin:** os comandos do Addy chamam `agent-skills:<skill>`, nome que sÃ³ existe dentro do plugin. Copiados como arquivos soltos, o instalador tira o prefixo.
- **NÃ£o sobrescreve** o que vocÃª jÃ¡ tem (use `--forcar` se quiser).

## Anatomia de uma skill (resumo)

```markdown
---
name: grill-me
description: A relentless interview to sharpen a plan or design.
disable-model-invocation: true
---
Call the Skill tool with "grilling".
```

- `name` e `description` sÃ£o tudo o que o agente lÃª de cada skill instalada; o corpo sÃ³ carrega quando ela Ã© acionada. A descriÃ§Ã£o Ã© o gatilho.
- `disable-model-invocation: true` = sÃ³ roda quando vocÃª chama (o agente nunca aciona sozinho).
- Uma skill pode chamar outra (o `grill-me` sÃ³ chama a `grilling`).

## Atualizar

```bash
scripts/atualizar.sh --conferir   # hÃ¡ versÃ£o nova nos originais?
scripts/atualizar.sh              # copia de novo (sem .git/.github), regrava FONTE.md e o catÃ¡logo
bash tests/run.sh                 # 18 verificaÃ§Ãµes: pacotes, catÃ¡logo, conflitos, instalador
```

## CrÃ©ditos e licenÃ§as

O conteÃºdo de `pacotes/` Ã© dos autores originais, sob licenÃ§a MIT, mantida em cada pasta (`LICENSE`):
[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) Â· [mattpocock/skills](https://github.com/mattpocock/skills) Â· [poteto/plugins (pstack)](https://github.com/poteto/plugins/tree/main/pstack).
Scripts, catÃ¡logo, perfis e guia deste repositÃ³rio: MIT, INEMA.CLUB.

Cursos gratuitos de IA: **https://inema.club**

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe
ï»¿# trio-skills

[![trio-skills](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O trio-skills junta num sêÂ³ lugar os trêÂªs pacotes de skills mais usados para agentes de programaêÂ§êÂ£o: o do Addy Osmani, o do Matt Pocock e o pstack da Lauren Tan. Uma skill êÂ© um arquivo de instruêÂ§êÂµes que ensina o agente (Claude Code, Codex, Cursor) a trabalhar de um jeito. O projeto serve para quem programa com agentes e quer usar essas skills sem instalar tudo de uma vez. Ele cataloga as 97 skills por etapa do trabalho, mostra quais têÂªm o mesmo nome e instala um perfil leve, mêÂ©dio ou pesado. Para usar, basta Git e Python 3.

Os trêÂªs pacotes de skills de engenharia mais usados com agentes de IA, **clonados, organizados e prontos para instalar por perfil**:

| pacote | autor | skills | foco | pasta |
|---|---|---|---|---|
| agent-skills | Addy Osmani | 25 + 9 comandos + 4 revisores | o ciclo completo: definir ê¢â â planejar ê¢â â construir ê¢â â verificar ê¢â â revisar ê¢â â publicar | `pacotes/addy-agent-skills` |
| skills | Matt Pocock | 38 | alinhar antes de construir (grill-me, to-spec, tdd, diagnosing-bugs) | `pacotes/pocock-skills` |
| pstack | Lauren Tan (poteto) | 34 (20 de princêÂ­pio) | provar que funciona; plugin do Cursor com o roteador poteto-mode | `pacotes/pstack` |

Guia completo (PT/EN/ES): **https://linnoff88-dev.github.io/arckhe-/guia/**

ê¢âÂ¶ê¯Â¸Â **VêÂ­deo têÂ©cnico (passo a passo, 4 min 36):** https://www.youtube.com/watch?v=QiKrfsTcRi0

## Por que este projeto

Instalar os trêÂªs inteiros em todo projeto êÂ© o erro mais comum: skill demais ocupa contexto, dispara sem vocêÂª querer e **nomes repetidos colidem** (o agente escolhe uma e vocêÂª nêÂ£o sabe qual). Aqui vocêÂª:

1. **LêÂª** os trêÂªs pacotes lado a lado, com a versêÂ£o e a licenêÂ§a de cada um (`pacotes/*/FONTE.md`).
2. **Consulta o catêÂ¡logo** das 97 skills por etapa (`catalogo/CATALOGO.md`).
3. **VêÂª os conflitos** de nome, inclusive com o que jêÂ¡ estêÂ¡ instalado na sua mêÂ¡quina.
4. **Instala por perfil** ê¢â¬â a cerimêÂ´nia acompanha o risco.

## Uso rêÂ¡pido

```bash
git clone https://github.com/linnoff88-dev/trio-skills && cd trio-skills

python3 scripts/catalogo.py                    # gera catalogo/CATALOGO.md e catalogo.json
python3 scripts/conflitos.py --instaladas      # nomes repetidos: pacotes êâ sua mêÂ¡quina

scripts/instalar.sh --perfil leve --destino ./.claude/skills --dry-run   # veja antes
scripts/instalar.sh --perfil leve --destino ./.claude/skills             # instale
```

| perfil | quando | o que entra |
|---|---|---|
| `leve` | ajuste pequeno, tela, protêÂ³tipo | grill-me + grilling + tdd (Pocock) |
| `medio` | recurso novo | grill-me + spec, planejamento, implementaêÂ§êÂ£o incremental, TDD e revisêÂ£o do Addy + comandos /spec /plan /build /review |
| `pesado` | produêÂ§êÂ£o, seguranêÂ§a, algo irreversêÂ­vel | as 25 do Addy + 9 comandos + 4 revisores + grill-me |
| `pstack` | Cursor | sêÂ³ explica: `/add-plugin pstack` no Cursor (ele depende do roteador e dos 20 princêÂ­pios juntos) |

`--destino` êÂ© a pasta de skills do agente: `./.claude/skills` (sêÂ³ este projeto) ou `~/.claude/skills` (todos os seus projetos no Claude Code).

## O que o instalador resolve

- **Checklists do Addy:** as skills dele apontam para `../../references/`. Instalar uma skill avulsa (inclusive pelo `npx skills add --skill`) perde essa pasta; aqui ela vai para `<destino>/../references`, e os links funcionam.
- **Comandos fora do plugin:** os comandos do Addy chamam `agent-skills:<skill>`, nome que sêÂ³ existe dentro do plugin. Copiados como arquivos soltos, o instalador tira o prefixo.
- **NêÂ£o sobrescreve** o que vocêÂª jêÂ¡ tem (use `--forcar` se quiser).

## Anatomia de uma skill (resumo)

```markdown
---
name: grill-me
description: A relentless interview to sharpen a plan or design.
disable-model-invocation: true
---
Call the Skill tool with "grilling".
```

- `name` e `description` sêÂ£o tudo o que o agente lêÂª de cada skill instalada; o corpo sêÂ³ carrega quando ela êÂ© acionada. A descriêÂ§êÂ£o êÂ© o gatilho.
- `disable-model-invocation: true` = sêÂ³ roda quando vocêÂª chama (o agente nunca aciona sozinho).
- Uma skill pode chamar outra (o `grill-me` sêÂ³ chama a `grilling`).

## Atualizar

```bash
scripts/atualizar.sh --conferir   # hêÂ¡ versêÂ£o nova nos originais?
scripts/atualizar.sh              # copia de novo (sem .git/.github), regrava FONTE.md e o catêÂ¡logo
bash tests/run.sh                 # 18 verificaêÂ§êÂµes: pacotes, catêÂ¡logo, conflitos, instalador
```

## CrêÂ©ditos e licenêÂ§as

O conteêÂºdo de `pacotes/` êÂ© dos autores originais, sob licenêÂ§a MIT, mantida em cada pasta (`LICENSE`):
[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) êÂ· [mattpocock/skills](https://github.com/mattpocock/skills) êÂ· [poteto/plugins (pstack)](https://github.com/poteto/plugins/tree/main/pstack).
Scripts, catêÂ¡logo, perfis e guia deste repositêÂ³rio: MIT, ARCKHÉ AI.

Cursos gratuitos de IA: **https://ARCKHÉ AI**

---

Projeto  - ARCKHÉe
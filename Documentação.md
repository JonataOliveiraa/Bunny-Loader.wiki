# Documentação do Bunny Loader

O Bunny Loader é um loader de mods para o **Terraria Mobile**: um app Android
que sobe o jogo e roda mods escritos em JavaScript dentro dele, no formato do
tModLoader.

A documentação tem três partes, para três leitores:

## Para quem faz mods

[**Guias de mod**](Criando-mods): do primeiro hook ao chefe com música, na
ordem de leitura.

0. [Como funciona: do TL Pro ao Bunny Loader](Como-funciona)
1. [Hooks: mudar o que o jogo já tem](Hooks-do-zero)
2. [`ref` e `out`](ref-e-out)
3. [Custo e desempenho](Custo-e-desempenho)
4. [Conteúdo novo: as ideias](Conte%C3%BAdo-novo)
5. [Itens](Itens)
6. [Projéteis](Proj%C3%A9teis)
7. [NPCs: inimigos, moradores e chefes](NPCs)
8. [Jogador e buffs](Jogador-e-buffs)
9. [Blocos](Blocos)
10. [Sons e música](Sons-e-m%C3%BAsica)
11. [Conversa entre mods](Conversa-entre-mods)
12. [Globais e o mundo](Globais-e-mundo)
13. [A página do pacote](P%C3%A1gina-do-pacote)
14. [Opções do mod](Op%C3%A7%C3%B5es-do-mod)
15. [Classes de dano](Classes-de-dano)
16. [Golpes](Golpes)

[Pacotes de textura](Pacotes-de-textura): substituição de sprites usando PNGs, sem scripts.

## Para consultar

- [Métodos por classe](M%C3%A9todos-por-classe): índice completo gerado da API
  JavaScript, com assinaturas, herança, retorno da implementação base e limites.
  A [planilha Excel](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/referencia/metodos.xlsx) e o [CSV](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/referencia/metodos.csv)
  permitem filtrar os mesmos registros por classe e método.
- [O que cada classe tem hoje](Refer%C3%AAncia-das-classes): `ModItem`, `ModNPC`,
  `ModProjectile`, `ModPlayer`, `ModBuff`, `ModTile`... campo a campo, com o
  método do jogo por trás de cada um e o que ainda falta em relação ao
  tModLoader.
- [Hooks de ModPlayer](Hooks-de-ModPlayer): contratos de combate,
  itens, saltos, desenho, inventário, save e rede.
- [PlayerDrawLayer](PlayerDrawLayer): camadas personalizadas e inserção no cache de desenho.
- [Hooks de ModSystem](Hooks-de-ModSystem): geração, etapas GenPass, atualização, iluminação e rede.
- [Uso e munição de ModItem](ModItem-uso-e-muni%C3%A7%C3%A3o): animação, frames, seleção, consumo e diferenças do jogo móvel.
- [Cura de ModItem](ModItem-cura): cura normal e rápida, refs, atraso de poções e composição com ModPlayer.
- [Combate de ModItem](ModItem-combate): modificadores, permissões,
  hitbox, PvP, ordem entre classes e filtros nativos.
- [A ponte e o `bl`](Refer%C3%AAncia-da-ponte-e-bl): a sintaxe para falar com o
  jogo e todas as funções `bl.*`.

## Para quem mexe no Bunny Loader

[**O núcleo nativo**](N%C3%BAcleo): o C++ que roda dentro do jogo.

- [Visão geral e boot](N%C3%BAcleo)
- [Hooks por dentro](N%C3%BAcleo-hooks): ShadowHook, a cadeia, os slots, o
  despachante.
- [Threads e o motor JS](N%C3%BAcleo-threads-e-motor-JS): a trava do motor, a
  pilha por thread, `ifBusy`.
- [A ponte JS ↔ jogo](N%C3%BAcleo-ponte): nomes, tipos, structs, objetos
  segurados pelo coletor.
- [Conteúdo novo por dentro](N%C3%BAcleo-conte%C3%BAdo): tabelas por tipo, limites
  compilados, saves.
- [Entrada num servidor](N%C3%BAcleo-multijogador): sincronização de mods e
  texturas pela tela de Host, a conversa na entrada e a volta automática.
- [Pesquisa de shaders](N%C3%BAcleo-pesquisa-de-shaders): base interna de investigação,
  com evidências, limitações e próximos experimentos; suporte ainda não validado.

[**Histórico**](Hist%C3%B3rico): as decisões de arquitetura, as
investigações de crash e as rodadas de otimização, com os dados medidos.

As ferramentas de PC (build rápido, dump do jogo, testes, benchmark) estão em
[`tools/`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/README.md).

---

<sub>Página gerada de [`docs/README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/README.md). Edite lá: a wiki é regenerada a cada push na `main`.</sub>

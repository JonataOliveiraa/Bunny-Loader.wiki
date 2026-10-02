# Histórico

Registros de como o Bunny Loader chegou onde está: decisões, investigações e
medições. Ficam aqui como foram escritos, com o que se sabia **na época**. Onde
algo mudou depois, há uma nota no próprio documento; para o estado atual, vale
a [documentação do núcleo](N%C3%BAcleo).

| Documento | O que registra |
|---|---|
| [UNITY-HOSTING.md](Hist%C3%B3rico-Unity-hosting) | O que o `classes.dex` do Terraria revelou sobre hospedar a `UnityPlayer`, e o muro do PairIP. |
| [DECISAO-ARQUITETURA.md](Hist%C3%B3rico-decis%C3%A3o-de-arquitetura) | Os caminhos avaliados para pôr a `libbunny.so` dentro do jogo, e o que foi medido em cada um (inclusive a descoberta de que o hook funciona no emulador). O desenho final foi outro: o runtime do jogo integrado ao próprio app (ver [núcleo](N%C3%BAcleo#o-processo)). |
| [AVALIACAO-PONTE-E-CRASH.md](Hist%C3%B3rico-avalia%C3%A7%C3%A3o-da-ponte-e-crash) | A primeira medição da ponte JS → IL2CPP, a comparação com o V8, e a caça ao crash ao criar mundo. |
| [PONTE-OTIMIZACAO.md](Hist%C3%B3rico-otimiza%C3%A7%C3%A3o-da-ponte) | A otimização da ponte passo a passo (raízes, identidade, cache de método, índice rápido, wrapper barato), a causa real do crash ao criar mundo, e a pilha por thread do motor JS. |
| [FPS-45-TELA-90HZ.md](Hist%C3%B3rico-FPS-45-em-tela-de-90-Hz) | Os 45 fps cravados numa tela de 90 Hz: o arredondamento do `targetFrameRate` do Unity, a lista de jogos da Samsung (que ignora o manifest) e o alvo de 61. |
| [FUNDO-SUMINDO-NUVEM-DE-MOD.md](Hist%C3%B3rico-fundo-sumindo-com-nuvem-de-mod) | O fundo que sumia no celular: a máscara de nuvem do horizonte (`CloudMasks`) sem os tipos de mod, lida sem conferir o limite. **Confirmação no celular pendente.** |
| [DESEMPENHO-LOADER.md](Hist%C3%B3rico-desempenho-do-loader) | Quanto o loader dos mods custa por quadro (o custo fixo de entrar no JS, os hooks de métodos que a classe não escreve, o desenho em duas partes) e as três otimizações: marcas por tipo, o filtro `flag` e o JS de todo quadro sem closure. **Medição no celular pendente.** |
| [TRAVAMENTO-SAVE-DO-MAPA.md](Hist%C3%B3rico-travamento-no-save-do-mapa) | O jogo congelando ao entrar no mundo: o hook do save do mapa segurava o `LockObject` por fora da trava de cada pedaço, invertendo a ordem das travas com a thread do jogo. |

Os dados brutos (logs de crash, tentativas, rodadas de benchmark) estão em
[`dados/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/docs/historico/dados).

---

<sub>Página gerada de [`docs/historico/README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/historico/README.md). Edite lá: a wiki é regenerada a cada push na `main`.</sub>

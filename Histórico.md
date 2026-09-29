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

Os dados brutos (logs de crash, tentativas, rodadas de benchmark) estão em
[`dados/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/docs/historico/dados).

---

<sub>Página gerada de [`docs/historico/README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/historico/README.md). Edite lá: a wiki é regenerada a cada push na `main`.</sub>

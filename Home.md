<p align="center"><img src="https://raw.githubusercontent.com/JonataOliveiraa/Bunny-Loader/main/_icons/launcher/titulo.png" alt="Bunny Loader"></p>

# Bunny Loader

Loader de mods para o **Terraria Mobile**. É um app Android que sobe o jogo
dentro do próprio processo, intercepta métodos do código nativo gerado pelo
IL2CPP e roda mods escritos em **JavaScript**, no formato do tModLoader
(`ModItem`, `ModNPC`, `ModProjectile`, `SetDefaults`, `AI`...).

![A tela inicial do Bunny Loader](https://raw.githubusercontent.com/JonataOliveiraa/Bunny-Loader/main/docs/imagens/launcher-inicio.jpg)

- Mods em JavaScript (motor [QuickJS](https://github.com/quickjs-ng/quickjs),
  sem JIT), com acesso direto às classes do jogo e `hook()` em qualquer método.
- Conteúdo novo como no tModLoader: itens, armas, projéteis, pets, lacaios,
  inimigos, moradores com loja, chefes com música, blocos, paredes, buffs,
  receitas.
- Classes de dano (`DamageClass`): armas de "corpo a corpo", "mágica" ou de uma
  classe nova do mod (um ladino, um bardo), com bônus de dano, crítico,
  velocidade, penetração e repulsão por classe, herança entre classes e o nome
  dela no tooltip.
- Save limpo: o conteúdo de mod vai ao lado do save do jogo, pelo nome, e o
  mundo abre sem o mod.
- Mod Menu dentro do jogo: itens e NPCs de cada mod, e superpoderes.
- Opções de cada mod no menu de pausa, em **Config. dos Mods**: interruptor,
  barra e escolha única na tela de Configurações do próprio jogo (o
  `ModConfig` do tModLoader).
- Catálogo online: a aba **Explorar** do launcher lista os mods publicados e
  baixa e atualiza com um toque, sem conta e sem token no app.

![O Mod Menu, com os superpoderes](https://raw.githubusercontent.com/JonataOliveiraa/Bunny-Loader/main/docs/imagens/mod-menu-superpoderes.jpg)

<p align="center">
<img src="https://raw.githubusercontent.com/JonataOliveiraa/Bunny-Loader/main/docs/imagens/pausa-config-dos-mods.jpg" width="38%" alt="O botão Config. dos Mods no menu de pausa">
<img src="https://raw.githubusercontent.com/JonataOliveiraa/Bunny-Loader/main/docs/imagens/config-dos-mods.jpg" width="43%" alt="As opções do Example Mod">
</p>

> Este repositório **não** inclui os binários nem os assets do Terraria
> (`libil2cpp.so`, `libunity.so`, os dados do jogo), as classes Java da Unity
> nem a fonte Andy: eles ficam fora do Git e são integrados localmente, e o
> jogo só abre para quem tem o Terraria oficial da Play instalado. Os dumps em `refs/` são gerados localmente e nunca
> publicados. Algumas texturas da interface (fundos, ícones do menu, capas dos
> mods de exemplo) são recortes da arte do Terraria, gerados por
> `tools/ui-sprites.py` e `tools/mod-art.py`.

## Documentação

Tudo em [`docs/`](Documenta%C3%A7%C3%A3o):

- **[Criando mods](Criando-mods)**: do primeiro hook ao chefe com
  música e à publicação do pacote.
  1. [Hooks: mudar o que o jogo já tem](Hooks-do-zero)
  2. [`ref` e `out`](ref-e-out)
  3. [Custo e desempenho](Custo-e-desempenho)
  4. [Conteúdo novo: as ideias](Conte%C3%BAdo-novo)
  5. [Itens](Itens) · 6. [Projéteis](Proj%C3%A9teis) ·
     7. [NPCs](NPCs) · 8. [Jogador e buffs](Jogador-e-buffs) ·
     9. [Blocos](Blocos) · 10. [Sons e música](Sons-e-m%C3%BAsica)
  11. [Conversa entre mods](Conversa-entre-mods)
  12. [Globais e o mundo](Globais-e-mundo)
  13. [A página do pacote](P%C3%A1gina-do-pacote): descrição e
      changelog em Markdown, licença e autores com fotos em `authors/`.
  14. [Opções do mod](Op%C3%A7%C3%B5es-do-mod): o `ModConfig` e a tela
      "Config. dos Mods" do menu de pausa.
  15. [Classes de dano](Classes-de-dano): o `DamageClass`, os
      bônus por classe no jogador e as classes novas.
  16. [Golpes](Golpes): `CanHit`, `ModifyHit` e `OnHit` de
      item, projétil, NPC e jogador; `HitModifiers` e `HurtModifiers`.
  - [Pacotes de textura](Pacotes-de-textura): sprites em PNG, importação e prioridade entre pacotes.
- **Referência**: [métodos por classe](M%C3%A9todos-por-classe), com
  [planilha Excel](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/referencia/metodos.xlsx) e [CSV](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/referencia/metodos.csv);
  [o que cada classe tem hoje](Refer%C3%AAncia-das-classes) e
  [a ponte e o `bl`](Refer%C3%AAncia-da-ponte-e-bl).
- **[O núcleo nativo](N%C3%BAcleo)**, para quem mexe no Bunny
  Loader: [hooks](N%C3%BAcleo-hooks), [threads e o motor JS](N%C3%BAcleo-threads-e-motor-JS),
  [a ponte](N%C3%BAcleo-ponte), [conteúdo novo](N%C3%BAcleo-conte%C3%BAdo).
- **[Histórico](Hist%C3%B3rico)**: decisões, investigações e
  medições.

Os mods instalados ficam em `Android/data/com.bunnyloader/bunny_packs/<uid>/`,
e o jogo carrega de lá: dá para editar um mod direto no aparelho e só reabrir
o jogo.

## Um mod em 10 linhas

```js
// content/main.js: toda arma bate o dobro
Terraria.Item['void SetDefaults(int Type, ItemVariant variant)'].hook((original, self, type, variant) => {
    original(self, type, variant);
    if (self.damage > 0) self.damage *= 2;
});

bl.log('Dano em Dobro: ativo');
```

Os exemplos completos estão em [`samples/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/samples), do menor
([`DobroDeDano`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/samples/DobroDeDano)) ao [`ExampleMod`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/samples/ExampleMod),
o do tModLoader portado.

## Stack

| Camada | Tecnologia |
|---|---|
| App e launcher | Kotlin + Jetpack Compose |
| Núcleo nativo | C++20 (NDK + CMake) → `libbunny.so` |
| Hooks | [ShadowHook](https://github.com/bytedance/android-inline-hook) (inline, ARM64), com cadeia própria |
| IL2CPP | a API de embutir (`il2cpp_*`), por `dlsym`; tudo resolvido por nome |
| Motor de mod | QuickJS (quickjs-ng) |
| Dump do jogo | Il2CppDumper |

## Estrutura

```
app/src/main/
  kotlin/dev/bunnyloader/   App Android: launcher e a GameActivity que sobe a Unity
  cpp/                      Núcleo nativo (libbunny.so); mapa em docs/nucleo/README.md
  res/                      Recursos Android
samples/                    Mods de exemplo, do mais simples ao ExampleMod
docs/                       Documentação (guias, referência, núcleo, histórico)
tools/                      Ferramentas de PC: build rápido, dump, testes, benchmark
refs/                       Dump local do jogo (NÃO versionado)
```

## Build

Abra a pasta no Android Studio e deixe o **Gradle Sync** rodar: ele baixa o
Gradle e oferece instalar a plataforma SDK que faltar.

1. SDK Manager → aba **SDK Tools** → instale **NDK (Side by side)** e
   **CMake**.
2. Clone o QuickJS em `app/src/main/cpp/third_party/quickjs/` (ver o
   [README de lá](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/app/src/main/cpp/third_party/README.md)). Sem ele, o build
   passa e o motor de mods fica em modo stub.
3. O runtime do jogo (as `.so` em `app/src/main/jniLibs/arm64-v8a/` e os
   dados em `terraria1456_assets/`) não está no repositório; ver o
   [README da pasta](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/app/src/main/jniLibs/arm64-v8a/README.md). Sem ele, o app
   compila e instala, e a `GameActivity` diz que o runtime falta.
4. As classes da Unity (`app/libs/unity-classes.jar`) e a fonte Andy
   (`app/src/main/res/font/bunny.ttf`) também ficam fora do Git, por serem de
   terceiros. Sem o jar o jogo não sobe ([`app/libs/README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/app/libs/README.md));
   sem a fonte o app usa a Comic Neue ([`app/src/fontFallback`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/app/src/fontFallback/README.md)).

Atalhos:

| | |
|---|---|
| `-Pbl.nativeBuild=false` | Só o launcher, sem NDK nem CMake. |
| `-Pbl.uiOnly=true` | Sem os assets e as `.so` do jogo: o ciclo de interface cai para ~6 s ([`tools/ui.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/ui.sh)). |

### APK de release

`assembleRelease` assina com a chave de `keystore.properties`, na raiz (copie
[`keystore.properties.example`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/keystore.properties.example), que traz também o
comando do `keytool` para criar a chave). Também valem as variáveis
`BL_RELEASE_STORE_FILE`, `BL_RELEASE_STORE_PASSWORD`, `BL_RELEASE_KEY_ALIAS` e
`BL_RELEASE_KEY_PASSWORD`. A chave e o arquivo ficam fora do Git. Sem eles, o
APK de release sai sem assinatura.

Guarde a chave: o Android só atualiza o app por cima com a mesma assinatura.
Quem instalou um APK de debug precisa desinstalar antes de passar para o de
release.

### Dump do jogo

```bash
tools/dump.sh
```

Gera `refs/` (o `dump.cs` com todas as classes, campos e métodos do jogo) a
partir do Terraria instalado. Ver [`refs/README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/refs/README.md).

### Testes

Os testes são mods em [`tools/tests/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tools/tests), rodados no emulador por
[`tools/bench/run.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/bench/run.sh). Ver [`tools/README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/README.md).
O desenvolvimento é feito no MuMu Player (que roda o ARM do jogo por tradução,
e onde os hooks funcionam) e conferido em aparelho ARM de verdade.

## License

Bunny Loader is **source-available for noncommercial use** under the
[PolyForm Noncommercial License 1.0.0](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/LICENSE.md): use it, study it, modify it
and share it for free, but not to make money. Selling it, putting ads in it, or
locking features behind payment needs written permission.

- [LICENSING.md](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/LICENSING.md): what applies to each part, what counts as
  commercial use, and the clause that keeps mods under their authors' own
  licenses.
- [TRADEMARKS.md](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/TRADEMARKS.md): forks need their own name, icon and
  `applicationId`.
- [THIRD_PARTY_NOTICES.md](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/THIRD_PARTY_NOTICES.md): QuickJS-ng, ShadowHook,
  tModLoader, AndroidX and the parts this license does not cover (Terraria,
  Unity, the Andy font).
- [CONTRIBUTING.md](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/CONTRIBUTING.md) and [SECURITY.md](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/SECURITY.md).

The only official builds are the ones in this repository's
[Releases](https://github.com/JonataOliveiraa/Bunny-Loader/releases).

---

<sub>Página gerada de [`README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/README.md). Edite lá: a wiki é regenerada a cada push na `main`.</sub>

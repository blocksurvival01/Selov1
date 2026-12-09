# Selo de Origem — v1 (Fabric 26.4)

Mod do Nicolas: um bloco que revela a origem de um item e o histórico dele.

## O que a v1 faz

- **Bloco Verificador de Origem** (`selo-de-origem-71:bloco_verificador`):
  textura preta e azul, futurista. Sem receita e sem loot — só com
  `/give @p selo-de-origem-71:bloco_verificador` ou na aba de blocos
  funcionais do Criativo.
- **Como usa:** segure o item na mão e clique com o botão direito no
  bloco. No chat aparece: o item, **quem verificou** (o seu nome),
  a origem e o histórico.
- **O que o mod rastreia de verdade** (o selo fica guardado dentro do
  próprio item, num componente de dados):
  - Craftado → origem "Craftado" + "Craftado por <nome>"
  - Pego no chão → origem "Mundo" + "Pegado por <nome>"
  - Obtido no Criativo → origem "Criativo" (varredura 1x por segundo)
  - Guardado num baú → "Passou por um baú"
  - Histórico limitado aos últimos 15 eventos, sem repetir o mesmo
    evento duas vezes seguidas.
- **Privacidade do SMP:** baú aparece só como "Passou por um baú".
  Sem coordenada, sem dimensão. Não entrega a base de nenhum time.
- **Itens de antes do mod** (ou de comando em sobrevivência) aparecem
  como "Origem: sem registro" — sem inventar um palpite errado.

## Como compilar (o .jar)

### Jeito mais fácil: GitHub Actions (recomendado)

O projeto já tem o workflow pronto (`.github/workflows/build.yml`).
É só:

1. Criar um repositório no GitHub e enviar esta pasta
   (`git init`, `git add .`, `git commit`, `git push`).
2. Abrir a aba **Actions** do repositório e esperar o build terminar.
3. Baixar o artefato **Artifacts** — o `.jar` está em `build/libs/`.

### No computador (local)

Precisa do Java 25 instalado:

```bash
./gradlew build
```

O `.jar` sai em `build/libs/selo-de-origem-71-1.0.0.jar`.

> Atenção: neste computador aqui o Gradle não conseguiu rodar (o
> processo "daemon" dele não responde — testado com Gradle 8.14 e
> 9.8.2, Java 21 e 25, até num projeto vazio). Por isso o `.jar`
> **não foi gerado aqui** e o código ainda não foi compilado. O
> GitHub Actions é o caminho certo para compilar pela primeira vez.
> Se o build falhar lá, copia o erro e manda para a Muse: o erro
> aponta a linha exata que precisa de ajuste.

## Como instalar e testar

1. Coloque o `.jar` **no servidor e no computador de quem for jogar**
   (pasta `mods/`), junto com o Fabric API para 26.4.
2. Abra o mundo/servidor. No Criativo, pegue o Bloco Verificador de
   Origem na aba de blocos funcionais, ou use:
   `/give @p selo-de-origem-71:bloco_verificador`
3. Crafte qualquer item, segure-o na mão e clique no bloco.
   Deve aparecer no chat, por exemplo:
   `Verificado por Nicolas` / `Origem: Craftado` /
   `Histórico: - Craftado por Nicolas`.

## Limites conhecidos da v1

- **Precisa instalar no cliente também.** Um bloco totalmente novo
  só aparece para quem tem o mod instalado. A versão só-servidor
  usaria o Polymer — mas em 09/12/2026 o Polymer só tinha versão
  até o 26.4-rc-1, não para o 26.4 final (verificado no Modrinth).
  Quando sair o Polymer para 26.4, dá para portar o bloco para ele
  e aí ninguém precisa instalar nada no cliente.
- **Baú:** só registra quando o item é guardado pelo inventário
  (clicando no baú). Hopper e outros jeitos automáticos de mover
  item não passam por esse registro.
- **Origem "Mundo":** é o melhor palpite para item pego do chão
  sem selo (drop de mob, bloco quebrado ou item jogado por alguém).
- **Troca com villager / loot de estrutura:** ainda não carimbam a
  origem sozinhos. Se um item de mansão ou cidade ancestral for
  pego do chão, ele aparece como "Mundo" — a origem exata da
  estrutura é um passo seguinte.

## Arquivos principais

- `src/main/java/com/selodeorigem71/SeloDeOrigem71.java` — registro
  do bloco/item, aba do Criativo e varredura do Criativo.
- `src/main/java/com/selodeorigem71/block/BlocoVerificador.java` —
  o clique no bloco e as mensagens no chat.
- `src/main/java/com/selodeorigem71/data/` — `OrigemData` (o selo),
  `ModComponentes` (registro do componente) e `RastreadorOrigem`
  (carimbar origem e histórico).
- `src/main/java/com/selodeorigem71/mixin/` — `ResultSlotMixin`
  (craft), `ItemEntityMixin` (pegar do chão), `SlotMixin` (baú).
- `src/main/resources/assets/.../textures/block/bloco_verificador.png`
  — textura 16x16 preta e azul.

# Volumes do jogo

Cada volume é um arquivo `.json` nesta pasta. Todos seguem o mesmo padrão.
Um volume pode trazer **vários jogos**: cada jogo tem a sua seção no arquivo, e
no app só aparecem os jogos que têm conteúdo naquele volume.

Caminho no app: **Volume → Jogo → Categoria → Tema → Jogar**.

- `beta.json`: Volume Beta. **Vem dentro do app** e funciona sem internet.
- `indice.json`: a lista de volumes que o app mostra em "Baixar mais volumes".

## Formato de um volume

```json
{
  "formato": 1,
  "id": "volume-2",
  "nome": "Volume 2",
  "versao": 1,
  "cacaPalavras": [
    {
      "nome": "Animais",
      "temas": [
        {
          "titulo": "Urso-polar",
          "texto": "O urso-polar vive no Ártico, perto do Polo Norte...",
          "palavras": ["URSO", "POLAR", "ÁRTICO", "GELO", "MAR", "NADADOR", "PELE", "PRETA"]
        }
      ]
    }
  ]
}
```

| Campo | O que é |
|---|---|
| `formato` | Sempre `1`. Não mude. |
| `id` | Nome interno do volume, sem espaços nem acentos (ex.: `volume-2`). **Nunca mude depois de publicar**: o progresso das pessoas é guardado por ele. |
| `nome` | Nome que aparece no app (ex.: `Volume 2`). |
| `versao` | Comece em `1`. **Aumente sempre que corrigir algo** num volume já publicado. |
| `cacaPalavras` | Caça-palavras: as categorias, cada uma com seus temas. Opcional. |
| `memoria` | Jogo da memória: os temas de figuras (veja abaixo). Opcional. |

### Jogo da memória (opcional)

```json
"memoria": [
  { "nome": "Frutas", "figuras": ["🍎", "🍌", "🍇", "🍓", "🍍", "🍉", "🍒", "🥝", "🍋", "🍑"] }
]
```
- Pelo menos **8 figuras diferentes** por tema (o modo de 16 cartas usa 8 pares).
- Use emojis antigos e comuns: celulares velhos mostram um quadradinho no lugar dos mais novos.

### Regras para cada tema
- As **palavras precisam aparecer no texto** como estão escritas lá. Pode usar acento: na grade ele some sozinho.
- Coloque umas **10 palavras** por tema. A cada partida o jogo sorteia algumas, conforme o tamanho da letra escolhido.
- Coloque **pelo menos 5 palavras curtas** (até 6 letras): a grade de letras "Enormes" tem só 6 letras de largura.
- Palavras de **3 a 10 letras**.
- Textos de até umas **300 letras**, para caber na tela sem rolar.
- **Não mude o título de um tema já publicado**: o progresso das pessoas é guardado pelo título.

## Antes de publicar: confira

```bash
npm run validar
```

Ele mostra ❌ **erros** (precisam ser corrigidos) e ⚠️ **avisos** (vale a pena olhar).

## Como publicar no GitHub (grátis)

Os volumes ficam no repositório **público** `rafaelsntdev/jogos-volumes`, que recebe
**só esta pasta** (nada do código do app). Para publicar:

1. Salve as mudanças no git (commit) do projeto.
2. Rode:
   ```bash
   npm run publicar-volumes
   ```
   Ele confere os volumes (`npm run validar`) e, se não houver erros, envia esta pasta para o GitHub.

### Lançar um volume novo
1. Crie o arquivo (ex.: `volume-2.json`) e rode `npm run validar`.
2. Acrescente o volume no `indice.json`:
   ```json
   { "id": "volume-2", "nome": "Volume 2", "descricao": "...", "versao": 1, "arquivo": "volume-2.json" }
   ```
3. Faça o commit e rode `npm run publicar-volumes`. Pronto: todos os apps já instalados passam a mostrar o volume
   em "Baixar mais volumes". **Não precisa gerar APK novo.**

### Corrigir um volume já publicado
1. Corrija o arquivo e **aumente o `versao`** nele **e** no `indice.json` (os dois iguais).
2. Faça o commit e rode `npm run publicar-volumes`. O app mostra o botão "Atualizar".

Obs.: o GitHub pode levar uns 5 minutos para mostrar a versão nova.

# Como transformar em um site para varias cidades

Este projeto agora funciona como um modelo reutilizavel.

## Barra Bonita

A cidade atual continua funcionando com os arquivos em:

- `dados/cidade.json`
- `dados/pontos.json`
- `dados/linhas.json`
- `dados/horarios.json`

Abrindo `index.html` normalmente, o site usa esses dados.

## Nova cidade

Para criar uma nova cidade, crie uma pasta em `cidades` com o slug da cidade:

```text
cidades/
  jau-sp/
    cidade.json
    pontos.json
    linhas.json
    horarios.json
```

Depois acesse pelo seletor de cidades no topo do site ou diretamente:

```text
index.html?cidade=jau-sp
```

Em producao, o publico nao usa `localhost`. Voce publica o projeto em um dominio, por exemplo:

```text
https://seudominio.com
```

Nesse link unico, a pessoa escolhe a cidade no topo do site. Se quiser divulgar uma cidade especifica, use:

```text
https://seudominio.com/index.html?cidade=jau-sp
```

Voce tambem pode copiar a pasta `cidades/modelo-cidade` e renomear para o slug da nova cidade.

## Arquivo cidade.json

Modelo:

```json
{
  "slug": "jau-sp",
  "nome": "Jau",
  "uf": "SP",
  "marca": "JauBus",
  "titulo": "Transporte publico em tempo real",
  "descricao": "Encontre pontos, linhas e horarios de onibus em Jau.",
  "centro": {
    "lat": -22.2964,
    "lng": -48.5578,
    "zoom": 13
  },
  "contatoComercial": {
    "nome": "Sua empresa",
    "whatsapp": "",
    "email": ""
  }
}
```

## Padrao dos dados

Use o mesmo formato dos arquivos atuais:

- `linhas.json`: lista de linhas, com `id`, `nome`, `titulo` e `cor`.
- `horarios.json`: lista por `linhaId`, com array de horarios.
- `pontos.json`: lista de pontos, com `id`, `linhaId`, `ordem`, `nome`, `endereco`, `bairro`, `lat` e `lng`.

## Processo comercial rapido

1. Copie os arquivos de `dados` para `cidades/nome-da-cidade-uf`.
2. Altere `cidade.json` com nome, marca e centro do mapa.
3. Troque linhas, horarios e pontos nos JSON.
4. Teste com `index.html?cidade=nome-da-cidade-uf`.
5. Para vender, publique uma URL propria, como `seudominio.com/jau-sp` ou `seudominio.com/?cidade=jau-sp`.

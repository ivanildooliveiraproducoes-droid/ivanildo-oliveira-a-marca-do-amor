# A Marca do Amor — Ivanildo Oliveira Produções

Player público de músicas com reprodução no navegador e botão para baixar cada faixa.

## Adicionar músicas

1. Envie os arquivos de áudio autorizados para a pasta `music/`.
2. Edite `musicas.json` e adicione cada faixa. Exemplo:

```json
{
  "tracks": [
    {
      "title": "Nome da música",
      "artist": "Ivanildo Oliveira",
      "file": "music/nome-da-musica.mp3"
    }
  ]
}
```

3. Faça commit das alterações na branch `main`. O GitHub Actions publicará o site automaticamente; a primeira publicação pode levar alguns minutos.

O site exibe faixas da lista, permite buscar por título ou artista, reproduzir, avançar para a próxima e baixar os arquivos. Coloque apenas músicas que você tenha direito de distribuir. O repositório público torna o código e os arquivos enviados acessíveis publicamente.

## Publicação

O workflow em `.github/workflows/pages.yml` publica o site no GitHub Pages. Após a primeira execução bem-sucedida, o endereço será:

`https://ivanildooliveiraproducoes-droid.github.io/ivanildo-oliveiro-a-marca-do-amor/`

Se a publicação não iniciar, em **Settings → Pages**, selecione **GitHub Actions** como origem.

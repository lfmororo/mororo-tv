# Mororo.Tech TV

Tela inicial da Mororo.Tech para as TVs Android TV / Google TV da casa, sem anúncios.
Baseada no projeto de código aberto **[Free My TV](https://github.com/simbasjungles/free-my-tv)** (licença MIT,
© Free My TV contributors). A documentação original está em [README.upstream.md](README.upstream.md).

## O que muda em relação ao Free My TV

- Pacote próprio `tech.mororo.tv` e nome **Mororo.Tech TV**, com ícone e banner da Mororo.Tech
  (convive com o Free My TV sem conflito).
- Prateleira padrão: **Netflix, Globoplay, Disney+, Prime Video e Uniplay** (`MORORO_SHELF` em
  `app/src/tech/mororo/tv/HomeApps.java`). Dá para mudar na TV em Settings > Shelf.
- Papel de parede da Mororo.Tech já incluído em My Photos na primeira abertura (`app/assets/mororo/wallpaper.png`).
- Padrões para Ipu/CE: português, região BR, °C, relógio 24h, sem criptomoedas (`config.mororo.properties`).
- Sem atualização automática pelo GitHub: versões novas são instaladas por adb.

## Gerar o APK

O GitHub Actions (`.github/workflows/mororo-apk.yml`) compila a cada push em `main` e anexa o `MororoTechTV.apk`
aos artefatos do workflow; uma tag `v*` também cria um release. Precisa dos secrets do repositório:

- `MOROROTV_KEYSTORE_B64`: o arquivo `mororo-tv.keystore` em base64.
- `MOROROTV_KEYSTORE_PASS`: a senha dele.

Guarde o keystore: atualizações precisam ser assinadas com a mesma chave. Nunca faça commit dele nem de
`config.properties`.

## Instalar numa TV

```
adb connect <IP>:5555
adb -s <IP>:5555 install -r MororoTechTV.apk
```

Na TV: **Mororo.Tech TV → Home Screen → Mororo.Tech TV** e aceite o pedido de depuração. Para voltar ao original:
**Home Screen → Original**. Use só um launcher por vez: se o Free My TV estiver ativo, volte-o para *Original* antes.

## Sincronizar com o Free My TV

```
git remote add upstream https://github.com/simbasjungles/free-my-tv
git fetch upstream && git merge upstream/main
```

Ao trazer novidades, refaça a troca de `io.freemytv` por `tech.mororo.tv` nos arquivos novos.

# 🏔️ Family Trip Gramado

Guia de viagem em família por Gramado, Canela e Nova Petrópolis: previsão do tempo ao vivo, roteiro por período de férias, atrações, restaurantes, hotéis, Natal Luz, turismo com crianças e mapa.

## Estrutura

```
www/                      o app (HTML, manifest, service worker, ícones)
assets/                   ícone e tela de abertura do Android
capacitor.config.json     configuração do app Android
package.json
.github/workflows/
  pages.yml               publica o site no GitHub Pages
  android.yml             gera o APK automaticamente
```

## 1. Publicar no GitHub

1. Crie um repositório novo no GitHub (ex.: `family-trip-gramado`).
2. Envie todos os arquivos deste projeto para a branch `main` (arraste e solte pelo site do GitHub, ou use `git push`).
3. Em **Settings > Pages > Build and deployment**, escolha **Source: GitHub Actions**.
4. O site fica em `https://SEU-USUARIO.github.io/family-trip-gramado/`.
   No celular, abra o link e use "Adicionar à tela inicial" para instalar como app (PWA).

## 2. Gerar o APK

O GitHub gera o APK sozinho, sem precisar de Android Studio:

1. Abra a aba **Actions** do repositório e entre em **Gerar APK (Android)**.
2. Clique em **Run workflow** (ou espere o push terminar). Leva uns 5 a 10 minutos.
3. Abra a execução concluída e baixe **FamilyTripGramado-apk** em *Artifacts* (vem em .zip).
4. Descompacte, envie o `FamilyTripGramado.apk` ao celular e instale.
   No Android, permita "Instalar apps de fontes desconhecidas" quando pedido.

Dica: se criar uma tag (ex.: `v1.0.0`), o APK também aparece na aba **Releases**.

> O APK gerado é de depuração (debug): serve para instalar no seu celular. Para publicar na Play Store é preciso um APK/AAB assinado.

## 3. Compilar no seu computador (opcional)

Precisa de Node 22+, JDK 21 e Android SDK.

```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
cd android && ./gradlew assembleDebug
```

O APK sai em `android/app/build/outputs/apk/debug/app-debug.apk`.
Para o GPS funcionar, adicione em `android/app/src/main/AndroidManifest.xml` as permissões `ACCESS_FINE_LOCATION` e `ACCESS_COARSE_LOCATION`.

## Personalizar

- Textos, atrações, restaurantes e hotéis: edite as listas `P`, `R`, `H`, `KIDS` em `www/index.html`.
- Natal Luz: lista `NL`.
- Ícone: troque os PNGs de `assets/` e `www/`.

## Avisos

- Preços aparecem em faixas ($ a $$$) e mudam por temporada. Confirme no site oficial.
- A previsão usa a API gratuita Open-Meteo. Sem internet, mostra a última previsão salva.
- O mapa usa OpenStreetMap e as rotas abrem no Google Maps, com trânsito em tempo real.

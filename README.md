# Sovweb3.github.io

Repositório da raiz de `https://sovweb3.github.io/`, criado para publicar os **Digital Asset Links** (`.well-known/assetlinks.json`) exigidos pela Google Play (TWA / Trusted Web Activity) do **Passo Certo**.

## Arquivos

- `.nojekyll` — garante que o GitHub Pages sirva a pasta `.well-known/` (sem ignorar arquivos iniciados com ponto).
- `.well-known/assetlinks.json` — lista de assinaturas do app Android. Começa vazia (`[]`) até a chave de assinatura ser gerada no Google Play Console.
- `index.html` — redireciona `https://sovweb3.github.io/` para `https://sovweb3.github.io/passo-certo/`.

## Quando tiver a conta no Google Play Console

Em **Play Console → Configuração → Integridade do app → Assinatura de apps pelo Google Play**, copie o **SHA-256** do certificado da chave de assinatura do app e atualize `.well-known/assetlinks.json` para:

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "SEU_PACKAGE_NAME",
      "sha256_cert_fingerprints": [
        "AA:BB:CC:..."
      ]
    }
  }
]
```

> Se testar localmente antes da Play, você pode incluir temporariamente um segundo SHA-256 (da chave de upload/teste) no mesmo array e removê-lo ou mantê-lo junto com o da Play.

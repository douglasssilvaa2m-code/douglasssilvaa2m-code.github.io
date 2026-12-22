# AGENTS.md

## Resumo do sistema

Este repositório hospeda recursos públicos necessários à integração Android Trusted Web Activity (TWA) da conta. Atualmente, o conteúdo principal é a relação de verificação de aplicativo Android em `/.well-known/assetlinks.json`.

## Tecnologias

- GitHub Pages com arquivos estáticos.
- JSON de Digital Asset Links para Android/TWA.
- `.nojekyll` para impedir processamento Jekyll.
- Não há framework, compilação ou sistema de dependências.

## Organização

- `.well-known/assetlinks.json`: declaração de delegação entre o domínio público e o pacote Android `io.github.douglasssilvaa2m_code.twa`, incluindo fingerprint do certificado.
- `.nojekyll`: garante entrega direta dos arquivos estáticos.
- `README.md`: identificador mínimo do repositório.

## Regras para alterações pontuais

- Preserve `/.well-known/assetlinks.json` como um JSON válido e mantenha os campos `relation`, `target.namespace`, `target.package_name` e `target.sha256_cert_fingerprints`.
- Não altere o fingerprint ou o package name sem confirmar a chave de assinatura do aplicativo Android correspondente.
- Não remova `.nojekyll`, pois isso pode afetar a entrega de arquivos no prefixo `.well-known`.
- Sirva o repositório como GitHub Pages e confirme que `https://<dominio>/.well-known/assetlinks.json` retorna `application/json`/JSON válido sem redirecionamento.
- Faça uma alteração mínima por vez e valide o JSON antes do commit.

# Akasha Lab — Blue Team Academy

Aula interativa de **análise de malware, engenharia reversa e defesa (Blue Team)**, em português, num único arquivo HTML que roda offline no navegador.

A aula usa os samples de laboratório **inofensivos** `HexCore Defeat v6/v7` da AkashaCorporation para ensinar, camada por camada, como o malware moderno se esconde — e como detectá-lo, analisá-lo e defendê-lo.

## Como abrir

Abra o `index.html` no navegador (duplo-clique) ou hospede em qualquer servidor estático (GitHub Pages, etc.). Sem dependências, sem build.

> Mantenha o `index.html` e a imagem da logo (`Hydra Akasha (2).png`) na **mesma pasta** — a logo é referenciada por caminho relativo.

## Conteúdo (15 módulos)

| | Módulo | Destaque |
|---|--------|----------|
| 00 | Boas-vindas & ética | contrato de uso responsável |
| 01 | O mindset do analista | as 3 lentes: estática, dinâmica, behavioral |
| 02 | Anatomia do alvo | triagem real de um PE |
| 03 | Entropia & packing | **medidor de entropia interativo** |
| 04 | Assembly de bolso | primer de x86-64 acessível |
| 05 | FNV-1a na mão | **calculadora de hash interativa** |
| 06 | As 12 camadas de evasão | grid clicável atacante/defensor (E1–E12) |
| 07 | RE na prática | o pipeline de análise |
| 08 | Decompilador na real | comparação honesta HexCore × HexRays |
| 09 | Labs: decoders | **decoder de URL v6/v7 + playground de XOR** |
| 10 | v6 → v7: corrida armamentista | evolução da família |
| 11 | Detecção & defesa | YARA, MITRE ATT&CK, anti-evasão |
| 12 | Quiz final | **9 perguntas interativas com gabarito** |
| 13 | Carreira & estudo | trilha do iniciante ao profissional |
| 14 | Glossário | termos essenciais |

## Aviso

Material **educacional e defensivo**. Os samples referenciados são artefatos de teste inofensivos (comportamento único: abrir um link no navegador). Faça engenharia reversa apenas de binários que você tem direito legal de analisar, sempre em ambiente isolado.

## Créditos

Projeto da **AkashaCorporation**, co-fundada por **Bianca (ThreatBih)**.
A ferramenta de análise usada no lab é a **HexCore** (disassembler + lift Remill + decompilador Helix).

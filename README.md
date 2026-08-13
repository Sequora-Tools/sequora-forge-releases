# Sequora Forge

**Conformação de mídia offline para fluxos profissionais de edição no Windows.**

O Sequora Forge organiza lotes de mídia, inspeciona streams reais e cria mídia otimizada e proxies
para fluxos editoriais com Adobe Premiere Pro e DaVinci Resolve. O processamento acontece
localmente na máquina do usuário.

> Este é o repositório público oficial de **distribuição e releases**. O código-fonte do Sequora
> Forge é proprietário, fechado e mantido em um repositório privado. Os arquivos “Source code”
> gerados automaticamente pelo GitHub para este repositório contêm apenas esta documentação e não
> são o código-fonte do aplicativo.

## Downloads oficiais

As versões aprovadas serão disponibilizadas na página
[Releases](https://github.com/Sequora-Tools/sequora-forge-releases/releases).

Cada release estável deve oferecer:

- instalador completo do Windows;
- ZIP incremental contendo somente os componentes alterados naquela versão;
- `update-manifest.json`, usado pelo Sequora Forge Sync;
- `SHA256SUMS.txt` para conferência de integridade;
- notas da versão;
- licenças, avisos e código-fonte correspondente exigidos pelos componentes de terceiros
  redistribuídos.

Não há release pública enquanto uma versão não tiver sido validada e expressamente aprovada para
publicação.

## Atualizações

O instalador cria atalhos que iniciam o **Sequora Forge Sync** antes do aplicativo principal. O
Sync consulta somente a release estável mais recente deste repositório e:

1. compara a versão semântica remota com o `version.json` instalado;
2. pergunta ao usuário antes de baixar uma versão nova;
3. compara os hashes dos componentes instalados com o estado final descrito pelo manifesto;
4. baixa apenas os pacotes que contêm arquivos ausentes ou diferentes;
5. valida origem, tamanho e SHA-256 antes de substituir qualquer arquivo;
6. usa staging, backup e rollback antes de abrir o Sequora Forge.

Sem internet, sem atualização, ou se o usuário escolher “Não”, o aplicativo abre normalmente. O
Sync não coleta telemetria nem envia arquivos do usuário ao GitHub.

## FFmpeg: créditos, licença e procedência

O Sequora Forge distribui `ffmpeg.exe` e `ffprobe.exe` para executar o processamento multimídia. O
[FFmpeg](https://ffmpeg.org/) é software livre desenvolvido pelo projeto FFmpeg. **A Sequora não
criou, não compilou e não reivindica autoria sobre essa build.**

A distribuição inicial preparada para o Sequora Forge usa:

- **Build:** `ffmpeg version 8.1-full_build-www.gyan.dev`
- **Distribuidor da build pronta:** [Gyan Doshi / gyan.dev](https://www.gyan.dev/ffmpeg/builds/)
- **Formato:** Windows x86-64, estático, `release-full`
- **Licença informada pela build:** GNU GPL versão 3 ou posterior
- **Revisão do FFmpeg informada pelo distribuidor:**
  [`9047fa1b08`](https://github.com/FFmpeg/FFmpeg/commit/9047fa1b08)
- **Configuração e bibliotecas:** documentadas no `FFMPEG-GYAN-README.txt` incluído neste
  repositório e nos assets aplicáveis.

Toda release que redistribuir essa build deve disponibilizar, na mesma página, a licença GPLv3, o
README/configuração da build, hashes dos binários e acesso equivalente ao código-fonte
correspondente exato exigido pelas licenças aplicáveis. Se esses materiais estiverem ausentes, a
release não atende à política de conformidade deste projeto e não deve ser publicada.

Consulte:

- [Avisos de terceiros](THIRD_PARTY_NOTICES.md)
- [Licença GNU GPLv3 da build do FFmpeg](licenses/FFMPEG-GPLv3.txt)
- [Informações da build Gyan](licenses/FFMPEG-GYAN-README.txt)
- [Aviso proprietário do Sequora Forge](SEQUORA-PROPRIETARY-NOTICE.md)
- [Informações legais e de marca do FFmpeg](https://ffmpeg.org/legal.html)

FFmpeg é marca de Fabrice Bellard, criador do projeto FFmpeg. Sequora Forge é um produto
independente e não é afiliado, patrocinado ou endossado pelo projeto FFmpeg, por Gyan Doshi ou pelo
site gyan.dev.

## Código e direitos do Sequora Forge

O código-fonte, a arquitetura interna, os scripts proprietários, os nomes **Sequora**, **Sequora
Forge**, **C4** e demais elementos originais do produto não são publicados por este repositório e
permanecem reservados à Sequora, salvo indicação escrita em contrário.

As licenças de terceiros acompanham e regem exclusivamente os componentes aos quais se aplicam.
Nada neste repositório relicencia o código proprietário do Sequora Forge sob a GPL ou sob outra
licença de código aberto.

## Segurança e assinatura

Os binários podem ser distribuídos sem assinatura Authenticode durante a fase inicial. Nesse caso,
o Windows pode exibir avisos de reputação ou SmartScreen. O nome “Sync” é uma decisão operacional
baseada em testes com Microsoft Defender e não constitui promessa de contornar mecanismos de
segurança do Windows.

Baixe arquivos somente deste repositório oficial e confira `SHA256SUMS.txt`. Vulnerabilidades não
devem ser publicadas em issues; consulte [SECURITY.md](SECURITY.md).

## Aviso jurídico

Este material registra atribuições e a política de conformidade adotada pelo projeto. Ele não é
aconselhamento jurídico e não substitui revisão profissional antes da distribuição comercial,
especialmente quanto a licenças de codecs, patentes, marcas, proteção de dados e regras locais.

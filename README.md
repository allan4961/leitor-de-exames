# Leitor de Exames

Programa para Windows que lê laudos laboratoriais em PDF e monta um resumo
pronto para colar no prontuário, por exemplo:

```
11/11/2026
HMG HB 14,1 Leuco 9340 Plaq 143000
GLIC 106              A1C 6,4%
CT 156                TG 154
HDL 33                LDL 97
TSH 4,54              T4L 1,23
```

Desenvolvido por Dr. Allan Sobral (endocrinologista).

## Download

Baixe o instalador mais recente em **[Releases](../../releases/latest)**
(arquivo `LeitorDeExames-Setup-X.Y.Z.exe`) e execute.

- Requisitos: Windows 10 ou 11 (64 bits). Não é preciso instalar mais nada.
- Na primeira execução o Windows pode mostrar "O Windows protegeu o
  computador" (o programa ainda não tem certificado digital): clique em
  **Mais informações** e depois em **Executar assim mesmo**.
- Para atualizar, basta instalar a versão nova por cima. A partir da versão
  2.0 o próprio programa avisa quando há versão nova e se atualiza com a sua
  confirmação.

## O que o programa faz

- Lê PDFs de vários laboratórios (com texto ou escaneados, via OCR).
- Hemograma, bioquímica, lipídios, hormônios, vitaminas, sorologias, urina
  (EAS e albuminúria), curvas (glicêmica, lactose, GH) e outros.
- Destaca em negrito, na tela, os resultados fora da faixa de referência do
  próprio laudo (só quando a faixa é inequívoca).
- Calcula FIB-4, eTFG (CKD-EPI 2021) e PREVENT (AHA 2023) quando solicitado.

## Privacidade

Os laudos são lidos **somente no seu computador**. Nenhum dado de paciente é
enviado pela internet. A única conexão que o programa faz é consultar, ao
abrir, o arquivo `versao.json` deste repositório para saber se há versão nova.

## Aviso

O programa é um auxiliar de leitura: ele transcreve os valores do PDF para
facilitar o registro. Confira sempre os valores no laudo original,
especialmente em exames escaneados (o programa avisa quando o laudo foi lido
por OCR). Não substitui o julgamento clínico.

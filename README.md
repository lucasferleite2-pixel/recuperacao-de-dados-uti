# Recuperação de Dados — UTI dos Dados — skill

Skill de **manual de campo de recuperação de dados**: triagem por
sintoma, procedimentos de recuperação lógica executáveis por software,
guia de bancada para eletrônica e física (a ser executado por humano),
regras de doador, orientação de ferramentas e critérios de
viabilidade/recusa. Não é um programa que recupera HDs sozinho — e não
promete recuperação garantida.

## O que ela faz

- **Tria por sintoma** (clique, bip, não gira, não reconhece, SSD sem
  sinal, apagado/formatado/RAW, RAID, DVR) e diz o primeiro passo certo
  e as condições de parada.
- **Orienta recuperação lógica**: imagem forense com hash (FTK Imager,
  Paladin, HDD SuperClone, PSI Clone), R-Studio, UFS Explorer, DMDE,
  Reclame (RAID 5), DVR Examiner, RAW Image Viewer, Autopsy.
- **Guia a bancada de eletrônica**: diagnóstico de PCB, transplante de
  ROM, atalho Samsung (troca direta de PCB), solda e Salva Chip, reparo
  de pendrive, BGA reballing, teste de safe mode em SSD.
- **Guia a sala limpa**: abertura, descontaminação, destravamento de
  cabeças, sliders, head swap por modelo (Toshiba 2,5", WD 3,5", Seagate
  Slim ST1000LM035, Maxtor), regras de doador (irmão gêmeo, Pre-AMP,
  regra WD de capacidade maior→menor).
- **Compara hardwares** (Spark, RapidSpar, MRT, PC3000, PSI Clone,
  Rusolut VNR) pelos critérios técnicos do curso.
- **Avalia viabilidade e recusa**: mídia riscada/contaminada, monolítico
  rachado, SSD com criptografia sem solução = irrecuperável.
- **Orienta ransomware** (NoMoreRansom, não pagar) e destruição segura
  de dados (LGPD).
- **Orienta o atendimento**: diagnóstico preciso exige o dispositivo em
  mãos (orçamento à distância é impreciso) e o caminho recomendado é
  começar a atender com lógico + eletrônico antes de montar a sala limpa.

## O que ela NÃO faz

- Não executa trabalho físico: não abre HD, não solda, não troca cabeça,
  não opera PC3000/Spark. A skill orienta o humano; o humano executa.
- Não faz perícia forense (Módulo 11 é outra profissão) — só uma
  referência separada e delimitada em `references/pericia-referencia.md`.
- Não quebra criptografia de SSD nem recupera chip monolítico rachado
  ou mídia riscada/contaminada.
- Não garante recuperação. Nenhum procedimento aqui tem resultado certo.
- Não inventa procedimento para modelo sem cobertura — diz "sem
  procedimento conhecido".

## Ferramentas — funciona melhor com elas instaladas

Como manual, a skill funciona em qualquer lugar. Mas quando o agente
roda na máquina onde o disco está plugado, ela executa a parte lógica
(SMART, imagem, hash, recuperação) em vez de só orientar — instale:

```
sudo apt install gddrescue testdisk sleuthkit smartmontools hdparm
```

Detalhes (o que cada ferramenta faz e as condições) em `SKILL.md`, na
seção "Ferramentas" — incluindo a ordem de uso no fluxo lógico, com
exemplos de comandos (`smartctl`, `ddrescue` com log, `sha256sum`,
`testdisk`/`photorec`/`fls`/`icat` na imagem) e as travas (nunca
trabalhar no original, nunca usar `dd` em disco com falha). A parte
física continua humana: nenhum software abre HD, solda ou troca cabeça.

## Fonte

Método extraído do curso "Recuperação de Dados — UTI dos Dados" (Tom /
Wellington Rodrigues, Washington Almeida, Maurício Ressut e convidados),
a partir das transcrições das 148 aulas (178.311 palavras). Preços citados
no curso são de 2020–2021 e estão marcados como "de época" — nunca como
valores atuais. Os 3 PDFs do curso são criptografados com senha e não
foram lidos; nada deles está na skill (em particular, a skill não afirma
ter as chaves de descriptografia do GandCrab).

## Uso

Copie a pasta para o diretório de skills do seu agente e invoque pelo nome
`recuperacao-de-dados-uti`. Os procedimentos detalhados estão em
`references/`.

## Licença

MIT — veja `LICENSE`.

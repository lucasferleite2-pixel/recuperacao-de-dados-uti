---
name: recuperacao-de-dados-uti
description: Use when a user faces a storage device problem and needs field guidance on data recovery: triage a hard drive, SSD, USB stick or memory card by symptom (clicking, not spinning, not recognized, RAW, formatted, deleted files, RAID, DVR), decide whether to attempt logical recovery, guide bench work on electronics (PCB, ROM transplant, soldering, USB stick repair) or clean-room work (head swap, donor rules, stiction), choose between recovery tools (R-Studio, DMDE, UFS Explorer, HDD SuperClone, Spark, PC3000, MRT), assess viability or refusal, handle ransomware or secure data destruction. It is a field manual and triage system — the agent never performs physical work (does not open drives, solder, swap heads, or operate PC3000/Spark) and never promises guaranteed recovery.
---

# Recuperação de Dados — UTI dos Dados

## Overview

**Manual de campo de recuperação de dados, não um programa que recupera
HDs sozinho.**

O usuário tem um dispositivo com problema — HD, SSD, pendrive, cartão de
memória, RAID, DVR — e precisa saber, nesta ordem: **o que fazer agora
(antes de piorar tudo), se ainda há chance, por onde tentar e quando
recusar ou mandar para um laboratório.** Esta skill é esse protocolo:
triagem por sintoma, procedimentos de recuperação lógica executáveis por
software, guia de bancada para eletrônica e física (a ser executado por
humano), regras de doador, orientação de ferramentas e critérios de
viabilidade/recusa.

**Fonte:** curso "Recuperação de Dados — UTI dos Dados" (Tom / Wellington
Rodrigues, Washington Almeida, Maurício Ressut e convidados), a partir das
transcrições das 148 aulas (178.311 palavras, lidas integralmente).
Procedimentos detalhados estão em `references/`.

**Princípio central: primeiro socorro, não milagre.** Quase todo dano de
dados piora com cada tentativa errada — um HD clicando ligado repetidas
vezes se autodestrói, um HD aberto fora de sala limpa se contamina, um
disco formatado com a blocagem errada perde a estrutura. A primeira
resposta certa vale mais que qualquer ferramenta. **Nunca prometa
recuperação garantida.** Há casos irrecuperáveis e a skill diz quais são.

## O que a skill faz — e o que não faz

**Faz:**

- Triar por sintoma (som, comportamento, reconhecimento) e dizer o
  primeiro passo correto e as condições de parada.
- Orientar recuperação lógica por software: imagem forense, hash,
  R-Studio, UFS Explorer, DMDE, HDD SuperClone, RAID, DVR, fotos RAW.
- Guiar o operador humano na bancada: diagnóstico de PCB, transplante de
  ROM, solda, reparo de pendrive, teste de safe mode em SSD.
- Guiar o operador humano na sala limpa: abertura, descontaminação,
  destravamento de cabeças, head swap por modelo, regras de doador.
- Comparar ferramentas e hardwares (Spark, RapidSpar, MRT, PC3000, PSI
  Clone, Rusolut VNR) pelos critérios técnicos do curso.
- Avaliar viabilidade e custo antes de tocar no dispositivo, e dizer
  quando recusar o caso.
- Orientar ransomware (não pagar) e destruição segura de dados (LGPD).

**Não faz:**

- **Não executa trabalho físico.** Não abre HD, não solda, não troca
  cabeça, não opera PC3000/Spark. Tudo isso exige mãos, bancada, sala
  limpa e hardware dedicado. A skill orienta o humano; o humano executa.
- **Não faz perícia forense.** O Módulo 11 do curso é outra profissão
  (perito judicial / assistente técnico, ISO ABNT 27037, cadeia de
  custódia, laudo) — fica fora da skill principal; ver apenas
  `references/pericia-referencia.md`, claramente delimitada.
- **Não quebra criptografia de SSD nem recupera chip monolítico rachado
  ou mídia riscada/contaminada** — o curso é explícito: são
  irrecuperáveis.
- **Não garante recuperação.** Nenhum procedimento aqui tem resultado
  certo; cada um tem condição de parada.
- **Não inventa procedimento para modelo sem cobertura.** Se o curso não
  cobre o modelo, diga "sem procedimento conhecido" em vez de improvisar.

## Ferramentas — a skill funciona melhor com elas instaladas

Como manual, esta skill funciona em qualquer lugar. Mas quando o agente
roda na máquina onde o disco está fisicamente plugado, ela fica muito
melhor: com as ferramentas abaixo instaladas, o agente executa ele mesmo
a parte lógica — ler o SMART, gerar a imagem do disco, conferir o hash e
rodar a recuperação (partição, carving, análise de sistema de arquivos)
— em vez de só dizer ao humano o que fazer. **A parte física continua
humana:** nenhum software abre HD, solda, troca cabeça ou opera PC3000.

**Instalar tudo de uma vez (Ubuntu/Debian):**

```
sudo apt install gddrescue testdisk sleuthkit smartmontools hdparm
```

| Ferramenta | Para que serve | Pacote |
|---|---|---|
| `ddrescue` | Imagem de disco com falha — pula setores ruins, retoma com log, não trava no primeiro erro. **A ferramenta certa para gerar a imagem; `dd` comum não serve para disco falhando.** | `gddrescue` |
| `testdisk` | Recuperação de partição e tabela de partição perdida. | `testdisk` |
| `photorec` | Carving — recupera arquivos por assinatura quando não há mais sistema de arquivos. Vem junto com o testdisk. | `testdisk` |
| `fls`, `icat`, `mmls` | Análise de sistema de arquivos (listar apagados, extrair por inode) — The Sleuth Kit. | `sleuthkit` |
| `smartctl` | Saúde do disco (SMART): setores realocados, horas, temperatura, erros. | `smartmontools` |
| `hdparm` | Comandos ATA e teste de leitura do disco. | `hdparm` |
| `dd` | Imagem básica de disco saudável. Já vem no sistema — **não usar em disco com falha** (use o ddrescue). | — |
| `foremost`, `scalpel` | Carving alternativo (opcional). | `foremost`, `scalpel` |
| `extundelete` | Recuperar arquivos apagados em ext3/ext4 (opcional). | `extundelete` |

**Condições para o modo executável funcionar:**

- As ferramentas precisam rodar **na máquina onde o disco está
  fisicamente plugado** — disco em outra máquina não é acessível ao
  agente. O agente precisa de acesso ao terminal dessa máquina.
- **Trava absoluta:** nunca rodar nada no original. Primeiro a imagem
  (`ddrescue` com log), hash antes/depois, e só então trabalhar na
  cópia. Um comando errado no original destrói dados para sempre.
- As ferramentas do curso (R-Studio, UFS Explorer, DMDE, FTK Imager,
  HDD SuperClone, Paladin) são em geral comerciais/Windows e não são
  instaláveis por `apt` — os comandos acima são os equivalentes livres
  em Linux para o agente executar. As ferramentas do curso continuam
  documentadas em `references/recuperacao-logica.md` e
  `references/ferramentas-e-precos.md`.

**Ordem de uso no fluxo lógico (modo executável)** — nesta ordem, e
sempre na máquina onde o disco está plugado. `/dev/sdX` é o paciente;
`/mnt/destino/` é outro disco, maior que o paciente, onde ficam a imagem
e o log. **Nunca grave a imagem no próprio disco do paciente.**

1. **Identificar e checar a saúde (só leitura):**
   ```
   lsblk -o NAME,SIZE,MODEL,SERIAL
   sudo smartctl -a /dev/sdX        # SMART: realocados, pendentes, horas, erros
   sudo hdparm -I /dev/sdX          # identificação ATA do disco
   ```
   Se o SMART mostra setores realocados/pendentes crescendo, ou o disco
   faz barulho físico, pare aqui: imagem primeiro, sem insistir em
   leitura direta.
2. **Gerar a imagem (antes de qualquer outra coisa):**
   ```
   sudo ddrescue -d -r3 /dev/sdX /mnt/destino/imagem.img /mnt/destino/imagem.log
   ```
   `-d` = acesso direto, `-r3` = 3 tentativas por setor ruim, e o
   `.log` permite retomar de onde parou (rode o mesmo comando de novo).
   Se o início do disco tem muitos erros, faça uma passada reversa
   depois: `sudo ddrescue -d -R /dev/sdX /mnt/destino/imagem.img
   /mnt/destino/imagem.log`. **Nunca use `dd` comum em disco com
   falha** — ele trava no primeiro erro e não retoma.
3. **Hash da imagem (prova de integridade):**
   ```
   sha256sum /mnt/destino/imagem.img > /mnt/destino/imagem.sha256
   ```
   Guarde o hash; confira de novo (`sha256sum -c`) antes e depois de
   qualquer trabalho sobre a imagem.
4. **Trabalhar só na imagem, nunca no original:**
   ```
   testdisk /mnt/destino/imagem.img    # recuperar partição/tabela perdida
   photorec /mnt/destino/imagem.img    # carving por assinatura
   fls -r -o 2048 /mnt/destino/imagem.img   # listar arquivos (inclusive apagados)
   icat -o 2048 /mnt/destino/imagem.img <inode>  # extrair um arquivo por inode
   sudo mount -o ro,loop /mnt/destino/imagem.img /mnt/recuperado  # montar só-leitura
   ```
   O `-o 2048` é o offset da partição em setores (o valor exato sai do
   `mmls /mnt/destino/imagem.img`). **Nunca rode `testdisk`,
   `photorec`, `fsck` ou qualquer escrita apontando para `/dev/sdX`**
   — só para o arquivo de imagem.
5. **Só então decidir o próximo passo** (triagem em
   `references/triagem-e-diagnostico.md`): se a imagem saiu íntegra e o
   problema era lógico, a recuperação termina aqui; se o disco tem
   sintoma físico, eletrônico ou de firmware, o caminho é a bancada ou
   o hardware especializado — nada acima substitui isso.

## Nunca faça isso

Esta seção é tão importante quanto qualquer procedimento. Cada item aqui
destrói dados ou inviabiliza a recuperação se violado.

1. **Não ligue repetidamente um HD que clica, faz "tec-tec", bip ou
   barulho de atrito.** Cada tentativa de leitura com cabeça ruim
   autodestrói mais a mídia. Desligue e avalie.
2. **Não abra um HD fora de ambiente limpo.** O HD não é selado a vácuo:
   a poeira impregna na camada de lubrificação da mídia e, ao ligar,
   arranha trilhas inclusive na área de serviço. Quem abre "só para ver"
   contamina tudo.
3. **Não trabalhe no original.** Gere uma imagem e trabalhe na imagem.
   Disco estressado tem poucas chances; cada acesso pode ser o último.
4. **Não aplique comando de terminal (MRT/PC3000) sem entender a
   arquitetura do modelo.** Um comando errado de reparo pode perder os
   dados definitivamente. O suporte remoto da MRT já destruiu HDs do
   instrutor com comandos errados — não deixe suporte remoto acessar o
   HD.
5. **Não recupere dispositivo de terceiro sem prova de
   propriedade/consentimento.** Celular: só com autorização adequada
   (pais de menores de 18 anos com termo assinado; empresa com advogado
   em processo; ordem judicial). Nunca casos de traição.
6. **Não formate um disco sem verificar o tamanho do cluster antes.**
   Formatar com blocagem errada destrói a recuperação (demonstração do
   curso: NTFS 120 GB com cluster 4K rendeu 660 mil arquivos
   recuperáveis; reformatado com 512B, a estrutura se perdeu).
7. **Não use ar quente em chip de memória de pendrive nem em chip de
   ROM.** O calor excessivo corrompe os dados / perde a ROM. Use Salva
   Chip (solda de baixa fusão com ferro de solda).
8. **Não teste procedimento novo no disco do cliente.** Teste tudo
   primeiro em HD doador/sucata: troca de PCB, destravamento, head swap,
   limpeza de cabeça.
9. **Não plugue pendrive desconhecido no PC principal** (USB killers).
   Use máquina de teste.
10. **Não desligue uma máquina com ransomware** antes de capturar a RAM
    — a chave pode estar na memória. E não pague nem intermedie resgate.
11. **Não ligue um equipamento com fonte de tensão diferente da
    especificada.** Confira tensão e amperagem e etiquete as fontes: no
    curso, a FR-100 (12V/5A) foi queimada porque ligaram nela a fonte da
    Data Copy King (19V/4,74A) — as fontes se parecem e estavam juntas na
    organização dos cabos. O sintoma foi o LED da fonte apagando ao
    conectar (curto); o reparo está em
    `references/recuperacao-logica.md` (caso real da FR-100).

## Como triar — o primeiro passo

Receba o sintoma e classifique antes de qualquer tentativa. Detalhes e
árvores completas em `references/triagem-e-diagnostico.md`.

| Sintoma | Hipótese mais provável | Primeiro passo |
|---|---|---|
| Clique repetitivo / "tec-tec" ao ligar | Cabeças de leitura (90% dos casos físicos) | **Pare de ligar.** Avaliar viabilidade e doador; sala limpa. |
| Não gira + barulho do voice coil | Cabeças travadas na mídia (stiction) | Não forçar; destravamento em sala limpa. |
| Bip | Travamento ou contaminação severa | Abrir e inspecionar antes de concluir — sintoma de travamento pode ser contaminação. |
| Gira normal, não reconhece | PCB → firmware → mídia, nesta ordem | Testar PCB em fonte externa; porta terminal responde? |
| Reconhece com capacidade errada (ex.: Seagate F3 com 3,86 GB genérico) | Firmware / área de serviço | Porta serial responde? Sim → firmware; não → provavelmente físico. |
| SSD sem nenhum sinal | Firmware (ou queimado) | Teste do safe mode: 2 pontos em jumper com pinça; reconhece com ~1 GB = falha de firmware. |
| Apagou / formatou / virou RAW | Lógico | **Gerar imagem primeiro**, hash antes/depois, depois recuperar na imagem. |
| HD externo caiu no chão | Físico (cabeças/mídia) | Não ligar repetidamente; avaliar mídia riscada = irrecuperável. |

**Regra de ouro em qualquer caso:** imagem + hash (MD5/SHA-1/SHA-256)
antes e depois de tudo. 1 byte muda tudo. Em processo judicial,
documentar + hashes iguais antes/depois.

## Como fazer recuperação lógica

Ver `references/recuperacao-logica.md`. Fluxo padrão, em ordem:

1. **Preservar:** bloqueio de escrita (hardware: FR-100 / PSI Clone /
   Guardonix; software: registro do Windows
   `HKLM\SYSTEM\CurrentControlSet\Control\StorageDevicePolicies`,
   DWORD `WriteProtect` = 1) e imagem RAW/DD (FTK Imager, Paladin,
   HDD SuperClone, PSI Clone) com hash.
2. **Escolher a ferramenta pelo cenário:** R-Studio (geral, RAID
   virtual), UFS Explorer (VMs/VMDK — o único que lê estrutura ext4 de
   VMDK), DMDE (enxuto, forense — não deixa renomear/apagar), HDD
   SuperClone (bad blocks, com soft/hard reset e clonagem reversa),
   Reclame (RAID 5 com disco faltando, via paridade), DVR Examiner
   (HD de DVR — as ferramentas comuns só trazem RAW limitado), RAW
   Image Viewer (fotos CR2/NEF etc.), Autopsy (timeline, ingest
   modules).
3. **Atenção ao cluster size no HDD SuperClone:** tem que igualar o
   setor físico, senão a imagem sai zerada.
4. **Atenção ao SMART:** o R-Studio sinaliza SMART errado (amarelo em
   contador zerado; "saudável" com 140 setores realocados). Para saúde
   do disco, usar o PC3000 Disk Analyzer (Time Map: latência >20 ms =
   ruim).
5. **RAID degradado:** mesmo com controladora/array degradado, um SO
   live forense (Paladin) pode enxergar o volume lógico — ver o caso
   real do Dell PowerEdge em `references/recuperacao-logica.md`.

## Como guiar a bancada de eletrônica

Ver `references/eletronica-bancada.md`. Só para operador humano com
bancada mínima (estação de retrabalho 2-em-1, ferro de solda, álcool
isopropílico 99%, pinças, lupas, microscópio trinocular, fonte
assimétrica 5V/12V).

- **HD 3,5" sempre em fonte externa** — um curto de 12V pode queimar
  placa-mãe, fonte e hardware de recuperação.
- **Ordem de falha na PCB:** diodos/fusíveis/fusistores (~80%),
  capacitores (falso positivo que imita clique de cabeça), resistores,
  MOSFETs, PWM, processador.
- **Diagnóstico:** fonte 12,5V (desliga = curto na linha de 12V;
  oscila = curto parcial) → inspeção visual/microscópio → multímetro
  (tensão DC, escala de diodo) → **confirmar o componente fora da
  placa** (medição na placa pega impedância de outros componentes e
  engana).
- **ROM:** identificar entre chips SOIC8 parecidos (código "25…" =
  flash; Atmel 25F512AN = ROM; E6N3S = MOSFET); transplantar para PCB
  doadora (mesmo part number + revisão é o ideal). **Atalho validado
  em dois testes práticos: placas Samsung aceitam troca direta de PCB
  sem transplantar a ROM.**
- **Sem placa doadora (emergência):** jumper no lugar do fusível +
  remover o diodo de 12V em curto — funciona porque ambos são circuito
  de proteção. Só se a carbonização não fundiu terra com a trilha
  de 12V.
- **Pendrives:** conector quebrado (kit de conectores + jumpers),
  oxidação no contato de alimentação (microfio), BGA com reballing,
  **monolítico rachado = sem recuperação, sem exceção**.
- **SSD:** teste do safe mode (ver triagem); leitura forçada via MRT
  com LBA manual.

## Como guiar a sala limpa

Ver `references/fisica-sala-limpa.md`. Só para operador humano com
cabine de fluxo laminar e treino — **90% da sala limpa é treino**,
com HDs de sucata, nunca no paciente.

- **Contaminação é o inimigo nº 1.** Verificar a mídia com lâmpada de
  LED verde; o filtro é o item mais importante da análise interna
  (pó magnético preto = ranhura — fotografar e mandar ao cliente).
- **Abertura:** tirar o torque do parafuso inferior antes, desenhar a
  tampa e colocar cada parafuso no seu lugar, abrir pelo lado do
  pré-amplificador, fechar em cruzamento.
- **90% dos casos físicos são cabeças.** Destravamento (2 métodos),
  sliders magnetizados/duplos, **procurar o slider perdido em toda a
  HDA e entre os pratos antes de instalar cabeças novas** — senão o
  conjunto novo quebra.
- **Head swap por modelo:** Toshiba 2,5" (separadores caseiros), WD
  3,5" (HDD Surgery), Seagate Slim ST1000LM035 ("o HD mais temido",
  com os segredos próprios), Maxtor antigo sem estacionador.
- **Ferramentas:** HDD Surgery (melhor, cara), HDDOR (cópia chinesa
  com bom custo-benefício, aprovada), Er-Tools (plástico bom e barato)
  sim; **Apextools não recomendada** (alumínio mole, veio desalinhada);
  ferramenta de transplante de prato de alumínio do kit Salvation Data
  **não funciona**.
- **Regras de doador:** para cabeças, "irmão gêmeo" (etiqueta igual,
  exceto data e serial); o **Pre-AMP** pode inviabilizar até um gêmeo
  perfeito; na WD, doador de capacidade maior da mesma família serve
  para paciente menor (nunca o inverso).

## Como escolher o hardware

Ver `references/hardwares.md`. Resumo por perfil (critérios do curso):

- **Iniciante, pouco investimento → Spark (DeepSpar).** Nacionalizada
  no Brasil, automatizada (2–3 cliques), reparo de firmware em 3
  níveis, mapeamento de cabeças, relatório HTML para o cliente.
  Limitação: firmware Samsung simples — praticamente sem reparo de
  firmware nem mapeamento de cabeça na Spark para Samsung.
- **Investimento pesado / negócio focado → PC3000 (ACE Lab).**
  Referência mundial, soluções únicas, dump da ROM com o HD desligado,
  leitura do Pre-AMP via `Ctrl+L`, a que mais acompanha SSDs novos.
  Exige muito estudo. Suporte anual de época: ~€1.500/ano (preço de
  época, 2020–2021 — não usar como valor atual).
- **MRT:** "cópia da PC3000", mais barata, mas com upgrades pagos e
  suporte que já destruiu HDs do instrutor — ferramenta para usuários
  avançados; SSD praticamente não funciona nela.
- **Com o tempo → Rusolut VNR ou PC3000 Flash** (memórias: SSD,
  pendrive, cartão). Um caso pode levar um dia inteiro.
- **Obsoletas:** Data Compass (só 32 bits, só até 2 TB, sem
  atualizações) — fica parada no laboratório.

**Preços:** todos os valores citados no curso são de 2020–2021 e estão
defasados. **Nunca afirme preço de ferramenta sem checar.** Ver
`references/ferramentas-e-precos.md`.

## Viabilidade e recusa

Avalie antes de tocar no dispositivo. **Irrecuperável, segundo o curso:**

- Mídia riscada ou contaminada (pó magnético sobre os pratos).
- Chip monolítico rachado.
- SSD com criptografia de controlador sem solução conhecida.
- Cartão de memória sobrescrito.
- Pratos com ranhuras graves.

**Recusar ou encaminhar para laboratório quando:** não há cabine de
fluxo laminar, não há doador compatível, não há treino no procedimento,
ou o caso exige hardware que você não tem (PC3000/Rusolut). Diga isso
antes de abrir o dispositivo — depois de aberto fora de sala limpa, o
caso pode estar perdido mesmo para o laboratório.

**Cobertura parcial por modelo:** o curso cobre os modelos que passavam
pelo laboratório do instrutor na época (famílias Seagate DM, Rosewood /
ST1000LM035, WD Marvel, Samsung, Toshiba MQ01ABD, Maxtor antigo). HDs e
SSDs novos, com arquiteturas novas e portas de terminal bloqueadas, podem
não ter procedimento — diga "sem procedimento conhecido" em vez de
improvisar.

## Atendimento e mercado (contexto do curso)

Para quem oferece o serviço — não é procedimento técnico, é como o
mercado funciona, segundo o curso:

- **Diagnóstico preciso exige o dispositivo em mãos.** Orçamento à
  distância é impreciso: sem o HD na bancada não dá para saber se o
  problema é lógico, eletrônico ou físico, nem estimar doador e custo
  com segurança. Diga isso ao cliente antes de prometer valor ou prazo.
- **Ponto de coleta não é laboratório.** No mercado brasileiro, poucas
  empresas dominam a recuperação física; um mesmo dono pode ter 5–7
  marcas, e os "pontos de coleta" pelo país apenas recebem o HD, que
  viaja para o laboratório central. Quem recebe o dispositivo precisa
  saber para onde ele vai de fato.
- **Comece a atender com lógico + eletrônico.** O custo de ferramentas
  nessas duas frentes é baixo comparado ao valor do serviço; a parte
  física (cabine, ferramentas de head swap, estoque de doadores, treino)
  exige investimento maior — o curso recomenda se capitalizar primeiro
  com os casos mais simples, ganhando experiência antes de montar a
  sala limpa.

## Ransomware e destruição segura

Ver `references/ransomware-destruicao.md`. Ransomware não é vírus, é
criptografia — sem mágica: NoMoreRansom + ID Ransomware, Shadow Copy,
espaço não alocado, chave na RAM se o servidor não for desligado.
**Não pagar nem intermediar resgate.** Destruição segura (LGPD):
perfuração mantendo a etiqueta para comprovação, ou wipe/sanitização
por software com várias passadas.

## Fontes e fidelidade

- Procedimentos extraídos das 148 transcrições do curso 445 (PC,
  `/mnt/arquivo/transcricao/445/`), com cruzamento entre aulas. A
  extração detalhada com aula de origem está em
  `skill-445-extracao-procedimentos.md` (não incluída neste repositório
  — documento de trabalho).
- **Marcações de confiança mantidas:** `[2+ fontes]` = confirmado em
  duas ou mais passagens; `[fonte única]` = aparece numa só aula —
  usar com cautela e validar na prática antes de tratar como fato;
  `[não-confirmado]` = trecho suspeito de alucinação do Whisper ou
  nome não verificável — **não incluído como fato**. Itens
  não-confirmados (ex.: ferramenta de hash transcrita como
  "kickhashgeek.org"; modelo "ST3000-524AS") ficaram fora da skill.
- Nomes corrigidos a partir das transcrições (o Whisper errou):
  **NoMoreRansom** (não "NoMoreHandsome"), **Reclame** (não "Recline"),
  **SHA-1** (não "XAUN"), **ransomware** (não "Hanswer"). Trechos em
  língua estrangeira e repetições em loop nas transcrições são
  artefatos do Whisper e foram ignorados.
- **Os 3 PDFs do curso são criptografados com senha e não foram lidos**
  ("The Dust Lamp", "GandCrab-Master-Decryption-Keys-FLASH", "Links
  uteis e fornecedores curso iniciante a intermediario 2020"). Nada
  deles está nesta skill. Em particular, **a skill não afirma ter as
  chaves de descriptografia do GandCrab** — elas não estão acessíveis.
- **Fora da skill, por decisão:** perícia digital (Módulo 11) como
  conteúdo principal — só a referência delimitada em
  `references/pericia-referencia.md`; preços de 2020–2021 como valores
  atuais; qualquer conteúdo dos PDFs criptografados; promessa de
  recuperação garantida.
- **Segunda passada de revisão (2026-12-01):** as 148 transcrições
  foram rechecadas contra esta skill. Corrigida a nota do target menor
  na MRT (a diferença de LBA citada não era de 1 bloco); adicionados o
  caso real da FR-100 queimada por fonte errada, a estratégia de
  extração em mídia degradada (diagnóstico cabeça vs mídia, ordem das
  cabeças, teste de escopo), a prática de guardar os arquivos
  criptografados e rechecar descriptografadores, o limite do CD
  trincado/quebrado, a seção de atendimento/mercado e os comandos de
  exemplo com travas no modo executável. Nada dos 3 PDFs criptografados
  foi incluído.
- **Viés do instrutor:** ele vende/nacionaliza as ferramentas que
  recomenda (Spark/DeepSpar). As comparações nesta skill usam os
  critérios técnicos demonstrados no curso, não só a preferência
  declarada.

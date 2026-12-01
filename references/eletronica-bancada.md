# Eletrônica — guia de bancada

Para operador humano com bancada mínima. **Testar tudo primeiro em HD
doador/sucata, nunca no paciente.** [2+ fontes]

## Bancada mínima

Estação de retrabalho 2-em-1 (com extrator de fumaça), ferro de solda,
álcool isopropílico 99%, pinças (inclusive de loja de dentista), chaves
Torx, lupas, microscópio trinocular, Salva Chip, fita Kapton, microfiação,
fonte assimétrica 5V/12V.

## Regras de primeira análise

- **Testar HDs 3,5" em fonte externa** — um curto de 12V pode queimar
  placa-mãe, fonte e hardware de recuperação. HDs 2,5" (só 5V) são mais
  seguros para testar direto.
- **Confirmar que a PCB é original via dump da ROM** antes de concluir
  diagnóstico.
- **Nunca plugar pendrive desconhecido no PC principal** (USB killers) —
  usar máquina de teste.
- **PCB tem que estar perfeita antes de qualquer teste de hardware mais
  avançado ou abertura em sala limpa.** [fonte única]

## Componentes — teoria básica (Maurício Ressut)

- **Resistor** — Lei de Ohm (V = R·I); série soma; paralelo tem
  equivalente; divisor de tensão. Resistor de baixo valor ("0000" /
  "0,010") tem praticamente a mesma tensão dos dois lados. Finalidade:
  limitar corrente, dividir tensão, polarizar transistor.
- **Capacitor** — armazena carga; carrega/descarrega rápido; em DC
  linear vira chave aberta após carregar. Em paralelo, um capacitor em
  curto derruba a malha toda (toda a malha mede curto) — localizar
  injetando tensão e sentindo o aquecimento com o dedo. Em série, acopla
  variação (sinal) e barra DC.
- **Indutor** — armazena campo magnético; inverso do capacitor: em DC é
  um fio (sem queda de tensão); bloqueia variação (filtro).
- **Diodo** — ânodo/cátodo; conduz num só sentido; queda de 0,6V
  (silício) / 0,3V (germânio) para romper a junção.
- **Medições (multímetro)** — tensão DC (escala 20V para medir 5V);
  continuidade (bip); escala de diodo (remover o componente da placa
  para ter certeza — na placa pega impedância de outros componentes);
  escala ômica (200Ω–20MΩ). Fusistor "000" = resistência zero, trabalha
  como fusível; "1R0" = 1Ω. Metodologia CTA: análise por quedas de
  tensão em vez de escala ômica (mais eficaz, exige mais estudo). Na
  placa: fusível tem que ter a mesma tensão dos dois lados; indutor
  idem; capacitor em paralelo tem tensão de um lado e 0 do outro; diodo
  de proteção de 12V: 12V de um lado, 0 do outro (correto).
- **Fluxo de energia na PCB** — DC → proteção → PWM → motor/atuador/
  processador → reguladores → ROM/RAM/sensor de temperatura/
  acelerômetro/pré-amplificador.

## ROM, firmware e motor

- **Firmware dividida** entre chip ROM e área de serviço nos pratos;
  P-List (defeitos primários, única por HD), G-List (defeitos
  adquiridos, manipulável — cheia causa modo busy/lentidão); media
  cache. Sintomas de ROM trocada: não acessa dados, capacidade errada,
  cliques que riscam a mídia.
- **Extração da ROM (3 opções)** — via MRT por SATA; via porta serial;
  dessoldando o chip + gravadora. Módulos: Heads Map, Flash, SA
  Translator, SA Adaptives, Micro Program. Verificação de modelo/nº de
  série no hex (ex.: WD10JPBX-75JC3T0).
- **Teste de motor** — delta (3 pontos) vs estrela (4 pontos, um comum);
  resistência esperada 2–4 ohms (0,7 = curto). Os valores exatos medidos
  numa aula (2,9 / 2,4–2,5 / 3,1–3,2 ohms) são [fonte única] — a faixa
  2–4 ohms é a regra geral. Falha de motor é rara em HDs atuais, exceto
  um modelo WD com tendência a travar; solução = transplante de pratos.

## Componentes que mais falham na PCB (ordem de prioridade)

1. Diodos/fusíveis/fusistores (~80% — circuitos de proteção).
2. Capacitores (falso positivo: imitam clique de cabeça).
3. Resistores.
4. MOSFETs/chaveadores/CIs especiais.
5. PWM (drive do motor).
6. Processador (detecção por aquecimento excessivo ou visual — torrado).

## Trocar vs reparar PCB; PCB doadora

- **Trocar vs reparar** — depende de gostar de eletrônica, habilidade de
  solda, ROM dentro do MCU (risco alto — nesses casos reparar em vez de
  trocar o MCU), tempo e disponibilidade de doadora.
- **PCB doadora** — mesmo part number + mesma revisão é o ideal;
  compatibilidade por layout (processador tem que ser idêntico; RAM
  compatibilidade média; PWM média); marcas cruzadas
  Seagate/Samsung/Maxtor. Fontes: estoque próprio, Mercado Livre, HDD
  Zone, Donor Drives, AliExpress.
- **Identificar a ROM entre chips SOIC8 parecidos** — buscar o código +
  "datasheet PDF" (ex.: Atmel = flash; STJ-009 = MOSFET, não ROM; E6N3S,
  E3P1S). ROM dentro da MCU em placas WD/Samsung — nesses casos reparar
  a placa. Drive SMOOTH BGA vs com pernas; Samsung com RAM integrada na
  MCU BGA.

## O pulo do gato — Samsung aceita troca direta de PCB

Em muitos modelos Samsung, os módulos essenciais da ROM são compatíveis
entre placas — **troca direta PCB por PCB, sem transplantar a ROM,
funciona**. Teste 1: 2× Samsung 1TB notebook, PCB M8 REV03, troca cruzada
funcionou nos dois sentidos. Teste 2: Samsung 320GB desktop, PCB com part
number/revisão totalmente diferente, processadores 88i8826D vs 88i8827 —
reconheceu também. **Testar sempre primeiro em HD doador, nunca no do
cliente.** [2+ fontes]

## Oxidação e limpeza da PCB

Contatos dourados vs pretos/oxidados causam falha de leitura. Materiais:
pinça fina (de dentista), pano de microfibra (não solta fiapo), álcool
isopropílico 99%, pincel antiestático, escova antiestática, fluxo Antec.
Procedimento: raspar só a área oxidada do contato → álcool isopropílico →
pano/pincel. A parte do pré-amplificador oxida mais fácil (sempre
energizada).

Caso real — HD 2,5" que não ligava (líquido escorrido, capacitores
pretos/verdes): limpeza com álcool + escova, ressolda com fluxo, remover
o capacitor muito oxidado (pad corroído) — **capacitor de filtro pode
ficar fora para teste rápido**; HD voltou a girar e foi reconhecido no
R-Studio.

## Soldagem e o truque do Salva Chip

- Solda com chumbo (pré-2006, brilhosa, fusão ~180 °C) vs lead-free
  (pós-2006, fosca, fusão ~220–230 °C). Estação de ar: 250 °C removeu
  solda com chumbo em 16 s; lead-free não saiu nem perto de 1 min a
  250 °C; a 300 °C saiu; para solda perfeita lead-free, ≥330 °C
  (depende do equipamento, fluxo de ar e temperatura ambiente — ~29–30 °C
  no teste).
- **Salva Chip (solda de baixa fusão) — regra de ouro: não usar ar quente
  em chip de memória de pendrive nem em chip de ROM** (calor excessivo
  corrompe dados / perde a ROM). Aplicar fluxo + Salva Chip nas
  perninhas com ferro de solda → o chip "samba" e sai sem estresse.
  Para instalar o novo chip: estanhar com solda comum (Salva Chip só
  serve para remover, não fixa bem). Ar quente só quando o chip tem terra
  embaixo (solda sob o chip). Também vale para conector USB (evita
  derreter o plástico). [2+ fontes]

## Defeito clássico em HDs externos

Conector USB 2.0/3.0 com pontos de terra fixos mas contatos soltos —
solda lead-free fraca, quebra por ciclos de aquecimento/resfriamento
(mesma causa de falhas em GPUs de Xbox/PlayStation e chipsets de
notebook). Testar empurrando a solda com ferramenta. Remoção do conector
com Salva Chip preserva o plástico e reaproveita o conector; trilhas
íntegras.

## Curto na PCB — casos reais

### Caso 1 (Seagate, não liga)

Sintoma: fonte 12,5V oscila (não desliga) = curto. Fusíveis de entrada
carbonizados (afetaram até a manta de proteção). Diagnóstico: multímetro
DC até 20V — 12V oscilando, 5V oscilando; escala de diodo — diodo 5V ok
(valor alto de um lado, menor estável do outro), diodo 12V em curto.
Dois caminhos: (a) transplantar a ROM para PCB idêntica, mesma revisão;
(b) reparar — limpar a área, trocar fusíveis + diodo de 12V.
Identificação da ROM no microscópio: chips de 8 pernas — 4184P = MOSFET;
25FU406B = ROM (tudo que começa com 25 = chip dessa linha); PCB nº
1005…, revisão B.

> O modelo exato do HD deste caso foi transcrito como "ST3000-524AS"
> **[não-confirmado]** — o padrão Seagate seria ST3000DM001 ou similar;
> o número exato não foi possível confirmar pela transcrição e por isso
> não entra como fato.

### Caso 2 (Seagate, não liga, sem oscilação da fonte)

MOSFET/resistor/capacitor/diodo testados — tudo normal; tensões primárias
presentes (13V no resistor de entrada, 12V no diodo 12V, 5V no diodo 5V,
alimentação na ROM, no motor e nos resistores) e mesmo assim não gira.
Diagnóstico por calor: câmera térmica (ou o dedo) — componente menor
junto ao processador aquecendo excessivamente, consumindo a tensão.
Alternativas: trocar esse CI (precisa de PCB doadora com o mesmo CI) ou
transplantar a ROM para PCB idêntica. Chips de 8 pernas parecidos: E6N3S
= MOSFET; Atmel 25F512AN = ROM; HG7BR/FDFS = outro componente (não
confundir).

### Recuperar sem placa doadora (solução de emergência)

Mesmo caso carbonizado do caso 1. **Se a carbonização não fundiu terra
com a trilha de 12V:** limpar os fusíveis → jumper no lugar do fusível
(fusível é ponte na trilha, pode ser curto-circuitado para teste) →
remover o diodo de 12V em curto (diodo de proteção pode ser removido;
manter o de 5V) → confirmar o curto do diodo fora da placa (multímetro,
escala de diodo) → remontar e testar na fonte 12V: HD funcionou.
Excepcional — salva o caso quando não há doadora nem prazo.

### Revisão — HD não liga, passo a passo consolidado

1. Fonte 12,5V (se desligar = curto na linha de 12V, provavelmente
   diodo de 12V).
2. Remover PCB → inspeção visual/microscópio.
3. Multímetro, escala de diodo: diodo 5V em curto; fusíveis sem curto
   aparente na placa.
4. **Confirmação sempre fora da placa:** fusível 12V com continuidade
   mas sem zerar (meia boca) + outro fusível totalmente aberto + diodo
   12V totalmente em curto.
5. Substituição com componentes retirados de outra placa diferente;
   remoção com estação de ar quente protegendo a área com fita Kapton
   (não desoldar/voar outros componentes).
6. Teste: HD girou, partição apareceu (case Orico).

## Pendrives

- **Tipos de chip** — SMD TSOP48 (mais comum, com perninhas), BGA
  (esferas de solda sob o chip), monolítico (controlador + memória num
  só encapsulamento, tecnologia mais nova, maior capacidade).
- **Defeitos em ordem** — trilhas rompidas; pendrive quebrado/partido ao
  meio; queimado (proteção/componentes/controlador, raramente a
  memória); bad blocks (memória flash deteriora mais rápido que HD);
  firmware (controlador).
- **Regra do transplante** — precisa do conjunto memória + controlador
  para PCB idêntica (mesmo modelo, mesmos componentes). Pendrive
  promocional com resina cobrindo o controlador: não dá para remover a
  resina sem quebrar o controlador — única opção é achar outro pendrive
  igual e transplantar o chip de memória. Remoção do chip de memória
  sempre com o cuidado de calor (Salva Chip).
- **Caso 1 — conector quebrado:** verificar no microscópio PCB, trilhas,
  controlador e perninhas do chip de memória. Atenção: algumas perninhas
  sem solda são contatos que não existem (só filete desenhado). Kit
  chinês com 5 opções de conectores USB para jumpers. Caso: 4 pads
  quebrados, um sem pad — raspar a trilha (remover a proteção verde)
  com ferramenta fina de dentista, ponto de solda, fixar conector
  externo; ligação pode ser direto no resistor da trilha. Resultado:
  pendrive 16 GB reconhecido, dados copiando.
- **Caso 2 — SanDisk, não quebrado nem queimado, não liga:** oxidação
  corroeu o contato de alimentação (terra, dados e alimentação na
  entrada; alimentação liga no primeiro capacitor). Teste de
  continuidade (escala de diodo): terra ok; alimentação sem contato com
  o capacitor. Solução: microfio do contato ao capacitor (fluxo na
  ponta do fio, solda, remover excesso com malha dessoldadora), testar
  continuidade, plugar — reconhecido, arquivos abrindo.
- **Caso 3 — monolítico:** controlador + memória integrados, sem
  eletrônica externa; capacidade grande (≥64 GB). Sintomas: dispositivo
  desconhecido ou nada reconhecido. **Primeira inspeção: rachadura
  (lupa) — se rachou, dados perdidos; nem a reconstrutora de memória
  (Rusolut/PC3000 Flash) resolve.** Caso SanDisk Ultra 64 GB: contato
  do conector 3.0 entortado/quebrado na ponta; desentortar parcialmente
  (manter altura para o contato superior) → reconheceu pedindo formatar,
  R-Studio viu capacidade total, arquivos abriram. Alternativa:
  microfios nos 5 contatos 3.0 para conector externo (kit do
  AliExpress).
- **Remoção de pendrive da case promocional** — estação de ar quente
  ~200 °C, ponteira fina, calor nas bordas para amolecer a cola; puxar
  com alicate (outro alicate segura) — calor só na lateral, não
  prejudica o chip.

## BGA reballing na prática

Esferas de solda = comunicação CI↔PCB. Sintoma típico: SSD/HD híbrido
volta a funcionar ao pressionar controlador/memória BGA;
conecta/desconecta. Esferas: 0,3 / 0,5 / 0,6 / 0,7 mm — usar o tamanho
adequado ao componente; stencil (molde) próprio para cada chip (Mercado
Livre/AliExpress).

Caso real — pendrive promocional quebrado, chip de memória BGA
parcialmente fora; PCB doadora enviada pelo cliente. Remoção: ar quente
até o ponto de fusão, leves toques para confirmar dessoldagem; sob o chip
havia mistura de fluxo + cola (tipo super bonder) dos fabricantes.
Instalação: limpar pads com malha + fluxo; aplicar pouco fluxo no chip
para segurar o stencil; colocar as esferas com espátula/pinça; remover
excesso; conferir todos os pontos do molde com esferas; calor até fusão.
Sinais de solda ok: chip dá leve descida e desliza sobre a PCB ao toque.
Teste: pendrive doador reconheceu após demora (normal pós-reballing:
pode aparecer como desconhecido/RAW pela temperatura sofrida; se não
reconhecer, verificar no gerenciador de dispositivos e tentar clonagem
via FTK/R-Studio). Pendrive 8 GB cheio reconhecido.

## SSD — defeitos, firmware e leitura forçada

- **Tipos de defeitos** — SSD falha mais que HD convencional; memória
  flash dura menos que mídia magnética. Componentes queimados (mesma
  lógica das PCBs de HD; diodo falha menos em SSD); solda (TSOP48/BGA,
  reballing); oxidação (mais componentes, solda lead-free); bad blocks
  (muito comuns em flash; tratar por software se o SSD permitir pular
  setores, senão hardware Spark/PC3000/MRT); firmware — o mais complexo,
  níveis suave/moderado/complexo; alguns controladores com criptografia
  ainda sem solução; PC3000 é a ferramenta que mais se atualiza e cria
  soluções. Firmware suave: entrar em safe mode e ter acesso, ou sair
  do safe mode restaurando capacidade total. Complexo: criar bootloader,
  trabalhar o translator.
- **Identificar falha de firmware** — ver `triagem-e-diagnostico.md`
  (§ 7, teste do safe mode).
- **Leitura forçada (MRT)** — SSD M.2 em modo busy. Adaptador M.2 (lado
  B) + conversor SAS→SATA. MRT porta 0, Power On → só busy. Dois pontos
  de safe mode em curto (segurar com pinça) + ligar MRT → SSD
  disponível. MRT ainda em beta para SSD (sem reconhecimento
  automático): criar caso direto para arquivo de imagem — Data Copy →
  Extended Image → selecionar capacidade manualmente (256 GB → LBA
  448397168). Leitura reversa e pular setores ruins possíveis. Falha de
  firmware parcial contornada.

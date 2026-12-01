# Hardwares de recuperação

## O princípio ("a mágica")

Acesso convencional (SO → APIs → kernel/drivers → SATA padrão → firmware
genérica) não foi feito para HD ruim — fica tentando até travar o PC.
Hardware especializado tem firmware customizada + SATA proprietário — não
quer saber se o HD está com defeito, quer saber se responde fisicamente.

Demonstrações de acesso: WD pós-head-swap reconhece normal na case. HD
clicando (lacrado, demonstração) reconhecido na Spark com partições
visíveis (raro — normalmente é caso de sala limpa; só tentar sem doador
com autorização do cliente e ciência do risco). Samsung ST5000LM012 em
busy no PC → Spark Nebula Diagnostics → status pronto, 71% dos setores
com dados, 100% legíveis.

## Spark Data Recovery (DeepSpar)

- Kit: cabo de dados, cabo de energia, USB 3.0, Windows 10; sem display,
  sem fonte (usar fonte ATX ou de case externa); Power ADD-ON (placinha
  opcional, liga/desliga o HD automaticamente); nacionalizada no Brasil
  (sem estresse de importação, custos pré-definidos); não faz tudo, mas
  para iniciante é excelente e dá retorno financeiro rápido.
- **Funcionalidades** — conectar ao servidor (checagem de
  ativação/licença); criar projeto (pasta de preferência num HD bem
  maior); ler projeto (retomar após queda de energia); gerar imagem (vem
  com versão gratuita do R-Studio; acompanha em tempo real
  íntegros/corrompidos/não processados); Spark Net Diagnostics (pode
  deixar o HD em status pronto — depende do HD); Firmware Repair (3
  níveis: 1 = só RAM, volátil; 2 = módulos não críticos em firmware e nos
  pratos; 3 = mudanças agressivas — só com 100% das cabeças boas; com
  cabeça instável, nem nível 2 nem nível 3); mapeamento de cabeças
  (desabilitar cabeça ruim); busca por arquivo específico; **gerar
  reporte em HTML para o cliente** (árvore + íntegro ou não; abre no
  WhatsApp; personalizável com logo — "só a Spark oferece isso", segundo
  o curso [fonte única]).
- **Limitação Samsung:** firmware simples → praticamente não há reparo de
  firmware nem mapeamento de cabeça na Spark para Samsung.
- **Testar cabeças e reparo de firmware (WD pós-head-swap)** —
  Diagnostics checa SMART, CPU, RAM, ROM, firmware, módulos, cabeças,
  mídia; Heads Health 0 e 1 = 100%; mapa de cabeça (duplo clique; possível
  bug), desabilitar cabeça 0 isola blocos vermelhos sem abrir o HD;
  reparo nível 2 para WD é o mais comum; mensagem "Firmware repair
  solution has found and successfully applied to the drive. The solution
  is permanent."
- **Firmware WD, caso real** — HD extremamente lento (vê pastas, não
  extrai) = falha corrigível com nível 2; muitos BADs → nível 3; após
  aplicar, reler os mesmos setores: dados corrompidos diminuem.
- **Rosewood que não funcionou na MRT (ST1000LM035)** — na Spark,
  mapeamento completo, desabilita uma cabeça, modo Skip Beds, imagem
  total; em alguns modelos, copiar cabeça por cabeça separadamente
  (primeiro cabeça 0, depois 1) resolve todos os corrompidos.
- **Firmware Seagate, caso real** — HD instável (busy↔erro) — tentar o
  reparo de firmware mais vezes; numa nova tentativa aplicou com sucesso
  (permanente); depois o mapeamento funcionou; corrompidos praticamente
  zeraram.

## RapidSpar ("mãe da Spark")

Portátil, maleta, para serviço on-site (cobrança por hora pericial);
adaptadores HD/IDE, SSD interno (cria projeto sem depender do PC), fonte;
target: montar no PC, wipe, security erase; source: gráfico de start;
imagem com skip beds/balanceado/dig beds; target deve ser igual ou maior
que o paciente; mesmo software da Spark; cara, mas vale para on-site e
para uso dentro da sala limpa (testar o head swap sem tirar o HD da
cabine).

## MRT Express

- Hardware PCI Express, chinesa, "cópia da PC3000" (mesma
  arquitetura/design/ícones); porta terminal (serial): pinos de
  diagnóstico do fabricante; cada fabricante tem arquitetura própria
  (Seagate F3, U5 etc.); adaptadores por marca (verdes = PC3000, pretos =
  MRT). Demo Samsung 2,5" com falha física: ao ligar, o terminal já
  reporta RAM 16 MB e logs de tentativas.
- **Cuidado: comando errado de reparo pode perder os dados
  definitivamente.** SSD praticamente não funciona na MRT. Custos de
  época: licença full offline, upgrade de software e habilitar SSD com
  preços de época (ver `ferramentas-e-precos.md`) — custo-benefício ruim.
  Suporte por Skype de madrugada com os chineses, ~US$50 por caso +
  pagamento se recuperar (preço de época); ele perdeu 3 HDs por comandos
  errados do suporte da MRT — **não deixar o suporte remoto acessar o
  HD**. Ferramenta para usuários avançados; no laboratório fica mais
  parada, para casos simples.
- **Caso WD 1 TB (cabeça 0 com defeito)** — ATA0, busy → pronto;
  auto-check → WDC Marvel, família FB Lite; Work with SA → Read Test
  (cabeças 0–3): cabeça 0 sem leitura nem escrita. Opções: trocar as
  cabeças (doador + sala limpa) ou recuperação parcial desabilitando a
  cabeça 0 (alinhar com o cliente). WD que não bate/clica mas faz ruído
  suave estranho = suspeita de cabeça.
- **Recuperação parcial** — Data Recover Tools → Data Explorer → Data
  Copy (Binary File) → target. **Atenção ao target: dois HDs USB
  parecidos — conferir o nº de série (via USB aparece o nº da case, não
  do HD).** Target menor que o paciente (ex.: LBA 1953525168 vs
  1953252567) — HDs do mesmo modelo saem de fábrica com alguns blocos a
  mais ou a menos, e o software já avisa que o target é menor; o target
  tem que ser igual ou maior que o paciente. Create Head Map; FastCopy
  para ignorar/pular setores; 500 setores para pular após erro; soft+hard
  reset; com a cabeça 0 ativa: blocos amarelos, lento, erros; desabilitar
  cabeça 0 + leitura reversa: velocidade boa, cópia funcionando.
- **Após a troca das cabeças** — teste novamente (todas respondem
  leitura+escrita); novo caso → Data Explorer → lê tabela de arquivos
  (GPT, 3 partições, notebook Acer) → Users → identificar o usuário mais
  importante → recuperar.
- **Dano parcial na mídia, heads OK** — 884 GB copiados de ~1 TB.
  Estratégia: ler início e fim (reverso) para testar performance, depois
  do início ao fim; pular 3.000 setores após erro; numa LBA (1854787327)
  o HD faz barulho físico forte — área localizada de dano ("buraco na
  pista"); programar start em LBA posterior e continuar — pula o setor
  ruim e segue.
- **HD reconhece com capacidade diferente (3,86 GB)** — falha clássica
  da arquitetura Seagate F3: modelo genérico ST-M13FQBL, 3,86 GB. Causas
  possíveis: mau contato na PCB, falha eletrônica da PCB, cabeças, área
  de serviço, mídia riscada. Filtro: porta serial responde? Não →
  provavelmente falha física; Sim → provavelmente firmware. Com terminal
  respondendo: comandos de baixo nível — reconstrução do tradutor,
  capacidade, limpeza da tabela SMART → HD reconhecido normalmente →
  dados acessíveis.

## PC3000 (ACE Lab, Rússia)

- Hardware PCI; a mais famosa/antiga do mundo; maior nº de engenheiros
  em engenharia reversa; muitas soluções únicas; add-ons (SSD, RAID —
  hardware só para RAID). Demonstração Pre-AMP: auto-check abre o
  utilitário da família; terminal: verificar se a porta está bloqueada
  ("Diagnostic Port Locked"); comando de versão; **Ctrl+L lê o
  pré-amplificador: Family ID, nº de cabeças, Pre-AMP (ex.: CA05)** —
  comparar com o doador. Recurso exclusivo: **com o HD desligado,
  trabalhar só com a ROM** — dump da ROM via terminal (selecionar Baud
  Rate), até com a PCB removida da HDA; "show information" traduz o
  hexadecimal: Pre-AMP type, mapa de cabeças, polaridade das cabeças,
  família, nº de série — sem ligar o HD. Suporte: renovação anual com
  preço de época (ver `ferramentas-e-precos.md`); suporte remoto russo
  acessa via terminal e resolve, mas não ensina; curso presencial na
  Rússia. Recomendada (ao contrário da MRT); uso constante em HDs sem
  falha física severa e com danos de firmware, principalmente SSDs; exige
  muito estudo.
- **Falha em 1 cabeça via terminal (ST1000LM035)** — nível 7, comando X
  maiúsculo → log com muitas falhas; resposta FFFF na cabeça 0 e na
  cabeça 1.
- **Toshiba MQ01ABD100 1 TB em busy** — auto-check retorna erro; seleção
  manual da família MQ01ABD → busy. Procedimento: desligar; **isolar as
  cabeças de leitura na PCB** → ligar → soft reset → não entra em pronto
  → hard reset → não entra → colocar em standby/sleep → remover o
  isolamento das cabeças → ligar novamente → hard reset → LEDs em status
  pronto → refresh HDD ID → modelo, serial, capacidade reconhecidos →
  tentar backup. 90% da firmware desse modelo Toshiba está na ROM.
- **Terminal após troca de cabeças — não desista** — Seagate
  pós-transplante com mesmo barulho e mesmo log de antes; ligar várias
  vezes prestando atenção em mudanças pequenas no barulho; numa
  tentativa, mudança no fim de uma batida → sincronismo → SATA Reset →
  LEDs verdes em pronto → autenticação manual → terminal responde →
  checar acesso às zonas → teste de resistência das cabeças ok.
- **Novos dados após recuperação parcial** — imagem completa com buracos
  (bad blocks por instabilidade da cabeça); após a troca das cabeças, a
  PC3000 mantém a cópia fiel da 1ª passada e lê somente o que faltou,
  somando à imagem → recuperação total.

## PC3000 Data Extractor avançado

Imagem reversa, desabilitar cabeças para isolar defeito, jump size, error
handling (tentativas até 255, pular 3–5 setores), modos UDMA 100 →
utilitário vendor (WDC Marvel), limitar escopo (600 GB de 1 TB, cauda
zerada), recuperação por árvore de arquivos/pasta (fotógrafo, 157 GB, 8
cabeças), velocidades 45 KB/s–5,8 MB/s, casos de dias; banco de dados não
tolera setor perdido.

### Estratégia de extração em mídia degradada (casos reais, M10-A3)

- **Testar se o fim do disco tem dados antes de montar o escopo.**
  Setor lido com sucesso mas zerado = área sem dados (o cliente nunca
  usou todo o disco). Não vale agredir o HD lendo área vazia: monte o
  projeto só até onde há dados (ex.: 600 GB de um HD de 1 TB, com a
  cauda zerada fora do escopo).
- **Diagnóstico cabeça vs mídia: desabilitar uma cabeça por vez e olhar
  a velocidade.** Se a velocidade sobe ao desabilitar uma cabeça, o
  problema é aquela cabeça; se continua baixa com qualquer cabeça
  desabilitada, é dano na mídia. No caso do curso, desabilitar as
  cabeças 0, 3 e 2 em sequência não resolveu — a mídia estava ruim, não
  uma cabeça específica.
- **Ordem: ler primeiro com as cabeças boas, depois com as difíceis.**
  Assim o HD é menos estressado e a maior parte dos dados sai antes de
  forçar as áreas ruins.
- **Novas passadas leem só o que faltou.** A imagem guarda os buracos
  (setores pulados) e cada passada seguinte tenta só esses setores, com
  error handling mais agressivo (mais tentativas, pular menos setores —
  ex.: pular 3 blocos / 5 setores). Num caso de banco de dados, isso
  levou a recuperação a mais de 95–98% dos dados.
- **Quando a imagem completa é inviável, recupere por pasta.** Num HD
  extremamente instável (fotógrafo, 157 GB, 8 cabeças), a cópia completa
  levaria mais de um mês — o instrutor montou a árvore de arquivos e
  recuperou só a pasta que o cliente precisava. É uma decisão comercial
  tanto quanto técnica: informe o cliente antes.
- **Casos de dias são normais aqui.** O primeiro caso do curso levou
  mais de um dia (89% em dois dias), com velocidade média de 5,8 MB/s e
  quedas para 45 KB/s nas áreas ruins. Não prometa prazo curto em mídia
  degradada.

## PSI Clone (CPR Tools)

Uma das ferramentas forenses mais antigas; desenvolvida por cientista que
trabalhou na NSA; princípio = integridade dos dados; tratamento de erros
extremamente avançado; cliente CPR2 via USB; lado A = somente leitura
(SATA/PATA), lado B = gravação (clone A→B); interface de software
completa (duplicação, clone, hashes, comparação) + informações do
dispositivo (SMART com contadores — ex.: ST2000LM007 2 TB; atributo B8
perto do limite 100 = preocupante; setores zerados = disco novo ou wipe);
tão boa quanto a FR-100 para clonagem, melhor no tratamento de erros;
usada em perícia e recuperação.

## Data Compass e Doctors (Salvation Data)

Pioneira; leitura reversa, mapeamento de cabeça, cópia sombra (shadow
copy); ficou limitada: sem atualizações, conexão IDE (adaptador para
SATA), só Windows 32 bits, só HDs até 2 TB; acesso à porta terminal via
"Doctors" (Samsung, Seagate, WD, Toshiba, Maxtor) — muito complexo,
suporte zero; preço de lançamento de época (ver
`ferramentas-e-precos.md`); hoje com preço de época no Mercado Livre; no
laboratório fica parada. **Obsoleta.**

## USB Stabilizer (DeepSpar) e Guardonix

Lançamentos mundiais, ainda em teste no curso. **USB Stabilizer:**
recuperação direta de HDs USB 3.0 sem converter a placa; software parecido
com o da Spark; alternativa à conversão USB→SATA (converter exige placa
SATA parecida e transplantar a ROM); limitação: sem reparo de firmware em
HD 3.0; serve para HDs instáveis e clonagem. **Guardonix:** igual, mas
para forense — porta write-blocked; mantém o hash mesmo com
instabilidade/desconexão do HD externo (problema crônico em perícia: 1
bit perdido muda o hash e pode perder o processo).

## Rusolut VNR (Visual NAND Reconstructor)

Para chips de memória (pendrive monolítico, cartão de memória, SSD);
cartão queimado não tem circuito para reparar — o VNR simula o controlador
interno do monochip e faz o dump. Processo: raspar a camada de proteção
do cartão/pendrive para acessar as trilhas → adaptador, ou
micro-soldagem nos pontos que o fabricante indica. Kit starter com
adaptadores para vários chips, incluindo BGA. Ferramenta mais
complexa/difícil do curso: sempre precisam do suporte do fabricante
(custo anual ou por caso); um caso pode demorar um dia inteiro (ou começar
num dia e terminar no outro), mesmo com cartão bom para teste. Concorrente:
PC3000 Flash com adaptador Spider (cabinhos finos tipo agulha nos pontos
exigidos — sem soldar fiações). Só Rusolut e PC3000 Flash dominam esse
mercado; "ferramenta do futuro".

## Encerramento + sugestões por perfil

- **Iniciante sem muito investimento → Spark** (nacionalizada, custos
  definidos, automatizada, "maquininha de fazer dinheiro", retorno
  rápido; "sem sombra de dúvidas a melhor opção").
- **Investimento pesado / negócio focado → PC3000** (referência mundial;
  soluções saem primeiro nela; única com soluções de verdade para SSDs
  novos; atualizações mensais) + manter a Spark (2–3 cliques resolvem em
  minutos o que na PC3000 levaria 20–30 min).
- **Com o tempo → Rusolut ou PC3000 Flash** (memórias: SSD, pendrive,
  celular sem criptografia).
- **Celular** — só trabalham com recuperação em 2 situações particulares:
  monitoramento de filhos menores de 18 anos (pais assinam termo) e
  serviços empresariais/ex-funcionário com advogado em processo
  (assistente técnico). Não fazem casos de traição (marido/esposa
  querendo ver o celular do outro — pode infringir a lei se o dispositivo
  não for do solicitante). Filtro no atendimento + taxa de análise alta +
  pedir nota fiscal do celular; casos da justiça: entram como peritos.

## Viés do instrutor

Ele vende/nacionaliza as ferramentas que recomenda (a Spark é
nacionalizada por ele; a RapidSpar e a DDI são da DeepSpar, parceira
comercial). As recomendações são coerentes com o conteúdo demonstrado,
mas compare pelos critérios técnicos acima, não só pela preferência
declarada.

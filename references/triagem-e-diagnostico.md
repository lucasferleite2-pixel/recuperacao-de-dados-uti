# Triagem e diagnóstico por sintoma

O primeiro atendimento de qualquer caso. Classificar antes de qualquer
tentativa — a tentativa errada é o que destrói o dado.

## Regras que valem para toda triagem

- **Nunca trabalhar no original — gerar uma imagem e trabalhar na
  imagem.** [2+ fontes]
- **Hash antes e depois de tudo** (MD5/SHA-1/SHA-256). 1 byte muda tudo.
  [2+ fontes]
- **Parar de ligar HD com sintoma físico.** Cada tentativa autodestrói
  mais a mídia. [2+ fontes]
- **Nunca abrir HD fora de ambiente limpo.** [2+ fontes]
- **Não gastar esforço em caso sem chance:** pratos riscados, cartão
  sobrescrito, monolítico rachado. [2+ fontes]

## Árvore de decisão por sintoma

### 1. HD faz clique repetitivo / "tec-tec" ao ligar

- **Hipótese:** cabeças de leitura — 90% dos casos físicos são cabeças.
  [2+ fontes]
- **O que está acontecendo:** o HD tenta achar a área de serviço e não
  consegue. Família Seagate DM (ST1000DM/ST2000DM/ST3000DM) com falha
  grande de cabeças tenta 3 vezes e se autodesliga; outro ST 3 TB tenta
  11 vezes — a diferença é definida pela ROM. HD 8 TB demora mais para
  atingir o RPM.
- **Ação:** **pare de ligar.** Barulho de atrito com ferro na rotação =
  deterioração progressiva. Avaliar viabilidade (mídia riscada =
  irrecuperável), estimar doador e custo, encaminhar para sala limpa.
  Só tentar sem doador com autorização do cliente e ciência do risco —
  um HD clicando reconhecido na Spark com partições visíveis é raro.

### 2. HD não gira + barulho do voice coil

- **Hipótese:** cabeças travadas na mídia (stiction). Ao desligar, a ROM
  manda o atuador para a área de descanso; energia cortada de repente ou
  queda do HD desligado pode deixar as cabeças presas à mídia.
- **Ação:** não forçar. Destravamento em sala limpa — ver
  `fisica-sala-limpa.md` (2 métodos: sem ferramenta, girando o prato
  anti-horário; e com a ferramenta Unstick, recomendado).

### 3. HD emite bip

- **Hipótese:** travamento ou contaminação severa.
- **Ação:** abrir e inspecionar antes de concluir. Caso do curso:
  Seagate 3,5" com sintoma de cabeça travada (bip) na MRT; ao abrir, HD
  completamente contaminado, pó magnético sobre a mídia, filtro em
  péssimo estado — encerrado sem sucesso. **Sintoma de travamento pode
  ser contaminação.**

### 4. HD gira normal, mas o computador não reconhece

- **Diagnóstico em camadas, nesta ordem:** PCB → firmware → mídia.
  1. PCB: fonte 12,5V oscila? Diodo em curto? (ver
     `eletronica-bancada.md`).
  2. Firmware: modo busy? Capacidade errada?
  3. Porta terminal responde? Sim → provavelmente firmware; não →
     provavelmente falha física.
  4. Mídia: SMART via PC3000 Disk Analyzer, mapa de latência
     (>20 ms = ruim). O R-Studio sinaliza SMART errado — não usar para
     diagnóstico de saúde.

### 5. HD reconhece com capacidade errada

- **Exemplo clássico:** Seagate F3 reconhecido como 3,86 GB genérico
  (modelo genérico ST-M13FQBL). Causas possíveis: mau contato na PCB,
  falha eletrônica da PCB, cabeças, área de serviço, mídia riscada.
- **Filtro:** porta serial responde? Não → provavelmente falha física;
  Sim → provavelmente firmware. Com terminal respondendo: comandos de
  baixo nível — reconstrução do tradutor, capacidade, limpeza da tabela
  SMART → HD reconhecido normalmente.

### 6. HD extremamente lento (vê pastas, não extrai)

- **Hipótese:** falha de firmware corrigível (nível 2 na Spark) ou
  muitos BADs (nível 3). Após aplicar o reparo, reler os mesmos setores:
  dados corrompidos diminuem.

### 7. SSD parou do nada, sem nenhum sinal

- **Teste do safe mode:** 2 pontos na PCB em jumper com pinça (curto) +
  conectar ao PC.
  - Reconhece com capacidade totalmente diferente (~1 GB) = **falha de
    firmware confirmada (não queimado)**. Caminho: PC3000 (bootloader +
    translator).
  - Sem jumper, não reconhece. Jumpers variam por modelo; ferramentas
    (PC3000) indicam a imagem do jumper pelo controlador; sem
    ferramenta, enviar o modelo do SSD por e-mail para o suporte.
- **Outro sintoma:** reconhece capacidade total (ex.: Kingston 240 GB,
  223,57 GB) mas desconecta ao iniciar o scan no R-Studio e reconecta
  sozinho — falha intermitente = BGA (memória ou controlador) →
  reballing.
- **Limite honesto:** alguns controladores têm criptografia sem solução
  conhecida; firmware de SSD tem níveis em que só a PC3000 (ou ninguém)
  resolve.

### 8. Apagou uma pasta / formatou o disco errado / HD virou RAW

- **Fluxo lógico completo:** gerar imagem primeiro (nunca trabalhar no
  original), hash antes/depois, escolher a ferramenta pelo cenário (ver
  `recuperacao-logica.md`).
- **Alerta da blocagem:** verificar o tamanho do cluster antes de
  qualquer formatação. Demonstração do curso: disco NTFS 120 GB
  formatado com cluster 4K → 660 mil arquivos recuperáveis; reformatado
  com 512B → estrutura limitada, R-Studio reclama "allocated ≠
  stored"; reformatar de volta para 4K restaura. **Formatar com
  blocagem errada destrói a recuperação.**

### 9. HD externo caiu no chão

- **Hipótese:** físico (cabeças/mídia).
- **Ação:** não ligar repetidamente. Avaliar mídia riscada =
  irrecuperável. Se as cabeças travaram, o destravamento é em sala
  limpa.

### 10. Pendrive / cartão não reconhece

- **Pendrive:** conector quebrado, oxidação no contato de alimentação,
  chip BGA solto, monolítico rachado. Ver `eletronica-bancada.md`.
- **Cartão de memória:** queimado não tem circuito para reparar — o
  caminho é o Rusolut VNR (simula o controlador). Cartão sobrescrito =
  sem chance.
- **Primeira inspeção no monolítico:** rachadura (lupa) — se rachou,
  dados perdidos; nem a reconstrutora de memória resolve.

## Diagnóstico por som — resumo

| Som / comportamento | Leitura |
|---|---|
| Clique repetitivo ("tec-tec") | Cabeças tentando achar a área de serviço |
| Bip | Travamento ou contaminação severa |
| Não gira + barulho do voice coil | Cabeças travadas na mídia (stiction) |
| Barulho de atrito com ferro na rotação | Deterioração progressiva da mídia |
| Tenta 3× e desliga / tenta 11× | Definido pela ROM (família Seagate DM) |
| Gira normal, sem leitura, sem barulho | Pré-amplificador em curto invisível — trocar o conjunto de cabeças |

## Quando o caso é irrecuperável (diga antes de tocar no dispositivo)

- Mídia riscada ou contaminada (pó magnético sobre os pratos).
- Chip monolítico rachado.
- SSD com criptografia de controlador sem solução conhecida.
- Cartão de memória sobrescrito.
- Pratos com ranhuras graves.

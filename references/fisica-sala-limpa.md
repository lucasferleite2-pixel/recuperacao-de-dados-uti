# Física e sala limpa — guia de bancada

Para operador humano com cabine de fluxo laminar e treino. **90% da sala
limpa é treino** — com HDs de sucata, nunca no paciente. Treino
progressivo: desmontar/fechar só a tampa → remover/recolocar o super-imã
→ remover/instalar uma cabeça → remover o super-imã inferior. Torque do
parafuso da cabeça de leitura afeta a leitura.

## Contaminação e ambiente

- **O HD não é selado a vácuo:** há circulação de ar limpo dentro da
  unidade; a poeira impregna na camada de lubrificação da mídia e, ao
  ligar, arranha trilhas inclusive na área de serviço → recuperação
  impossível. A mídia pode parecer perfeita a olho nu e estar
  contaminada: verificar com **lâmpada de LED verde** (Qianli iC Lamp
  Dust Detection, ou lanterna comum de LED verde potente — melhor com a
  luz apagada).
- **Cabine de fluxo laminar** — não é preciso sala fechada; basta a
  cabine. A deles: ABS Filtex CompactFlow H80, classe 100, filtro grosso
  + filtro HEPA, ar limpo na horizontal. Limpeza diária antes do 1º
  dispositivo: retirar utensílios, álcool isopropílico, deixar ligada
  ~10 min antes de trabalhar. Vantagem de comprar pronta: garantia +
  inspeção/certificação anual do fabricante.
- **Antes de abrir** — remover a PCB (não vai para a sala limpa;
  etiquetar paciente e doador); assepsia externa com pano de sala limpa
  + álcool isopropílico; limpar bem a área do adesivo/silicone de
  vedação.
- **Como abrir** — tirar o torque do parafuso inferior da cabeça de
  leitura ANTES de abrir a tampa (depois fechar de novo); remover a tampa
  sempre para cima, nunca alavancar pela lateral (entorta tampa/pino →
  vedação ruim); mesa de suporte (AliExpress) — parafuso central virado
  para o buraco da mesa; chave T9 no exemplo. Desenhar a tampa numa folha
  e colocar cada parafuso no seu lugar (tamanhos diferentes; o da cabeça
  de leitura afeta o voo do atuador). Abrir começando pelo lado do
  pré-amplificador/super-imã, nunca pelo lado dos pratos. Fechar em
  cruzamento (como torque de motor de carro).
- **Descontaminação inicial** — Clean Swab (limpador de sensor de
  câmera) para sujeira grossa da borda; Super Duster (AMG Chemicals, só
  importado) aplicado de longe; bola de ar pode chegar perto da mídia —
  bolas comuns acumulam sujeira e passam a contaminar: trocar
  mensalmente; recomendada VSGO Impi Air Blower (com filtro, dura ~1
  ano).

## Análise interna

- **3 itens na ordem** — (1) mídia: ranhuras graves?; (2) filtro: o item
  mais importante — pó magnético preto = ranhura/desmagnetização,
  fotografar e mandar no WhatsApp do cliente; bolinhas pretas no meio do
  filtro podem ser normais (carvão ativado) — comparar com o filtro do
  doador; (3) contar pratos e cabeças. Teste de rotação do motor.
  Arquiteturas: cabeça próxima ao motor (área a laser) vs estacionador
  (rampa) fora do prato.
- **Componentes internos** — motor, prato magnético, super-imã superior
  e inferior, atuador, cabeças de leitura com sliders, voice coil
  (dourado), pré-amplificador + flat + contatos com a PCB, limitador
  (pode estar no super-imã superior, numa pecinha removível ou numa
  borrachinha no atuador). **Super-imã inferior solto pode se mover ao
  remover o superior e destruir o atuador; ferramenta removedora de imã
  não é recomendada** (impacto pode quebrar a mídia).
- **Defeitos comuns** — 90% dos casos = cabeças de leitura. Limitador
  quebrado trava o atuador. Pré-amplificador torrado/queimado ou flat
  derretido por curto vindo da PCB. Mídia com muitas ranhuras = caso
  muito complexo ou irrecuperável. Motor com defeito é raro hoje.
  **Pré-amplificador em curto invisível** (sliders presentes, motor
  girando, HD sem barulho e sem leitura) → trocar o conjunto de cabeças.
  Contatos do pré-amplificador: remover pressionando por baixo, nunca
  puxar por cima.
- **Limitador — teste prático** — som repetitivo característico; segurar
  o limitador para trás manualmente → cabeças sobrevoam, acham a área
  de serviço, HD fica em status pronto.

## Cabeças travadas (stiction) — destravamento

Por que travam: ao desligar, a ROM manda o atuador para a área de
descanso; energia cortada de repente ou queda do HD desligado pode deixar
as cabeças presas à mídia. Sintoma: disco não gira, barulho do voice
coil.

- **Método 1 (sem ferramenta)** — girar o prato no sentido anti-horário
  com ferramenta no parafuso central do motor + empurrar o atuador por
  um buraco que NÃO esteja sobre a mídia. Ordem preferida: torque no
  disco primeiro, depois empurrar o atuador. O slider arrasta sobre a
  mídia — funciona em modelos resistentes, não recomendado em sensíveis.
- **Método 2 (com ferramenta Unstick, profissional, recomendado)** —
  levanta o atuador sem tocar no slider, gira o disco anti-horário e traz
  o atuador para fora sem contato com a mídia.
- **Nem sempre é só destravar** — Seagate Slim Rosewood com cabeça
  travada: cabeça entorta no estacionador; cabeças 0 e 3 perderam a
  aerodinâmica de voo; sempre inspecionar antes de ligar.

## Sliders — armadilhas

- **Sliders magnetizados** — sliders que se tocam grudam magneticamente
  e não se separam mais; sempre usar o separador.
- **Slider duplo (Seagate Slim Rosewood)** — slider solta e gruda em
  outro slider (visível no microscópio); sobrevoa com o dobro do tamanho
  e gera ranhuras severas.
- **Defeito no estacionador (WD 500 GB notebook)** — cabeça superior
  passa por baixo do estacionador → slider perdido; só o slider 2
  sobreviveu de 4.
- **Regra crítica: slider faltando pode estar ENTRE os pratos — procurar
  em toda a HDA antes de instalar cabeças novas**, senão o novo conjunto
  quebra ao procurar a área de serviço. Ao faltar slider, comparar com o
  HD doador; procurar em toda a HDA (remover o super-imã inferior e
  procurar dos dois lados; procurar entre os pratos — slider pode estar
  preso ao 1º prato, virado para baixo); **sempre remover o slider
  perdido antes de instalar cabeças novas**.

## Estudo de caso — WD RAID 1 (parecia simples, era físico)

HD1 violado, marca de digital nos pratos — irrecuperável. HD2 só em modo
busy; PCB trocada + ROM regravada, sem sucesso. Spark foi a única
ferramenta que reconheceu o HD (~16 h) — reparo automático em 2–3
cliques; tentativa de reparo de firmware nº 2 na Spark falhou. PC3000:
jumpers para modo kernel WD → bloquear acesso à área de serviço → subir
informações essenciais para RAM (HD não pode mais ser desligado) → HD
reconhece com capacidade diferente → leitura dos módulos essenciais ok →
ao tentar escrever a correção: erro — cabeças leem mas não escrevem;
única opção: trocar as cabeças. Doador lacrado, mesmo modelo, mesma
revisão; na sala limpa: cabeças travadas no estacionador quebrado (dentes
quebrados) — sem barulho de dano físico. Trocadas cabeças + estacionador.
Volta à Spark (~23 h): reconhece, sem acesso à árvore de pastas (setores
ruins); imagem: ~400 GB íntegros, 0 corrompido no início; final ~1 TB,
apenas 6 GB corrompidos; ~10 h de imagem durante a noite; imagem
explodida no R-Studio.

## Separadores

- **Caseiros** — termo-retrátil; jumpers cortados em tubinhos; plástico
  preto de placa-mãe de notebook (bom para 2,5"); plástico grosso de
  embalagem de remédio (para 3,5"); borrachinha do pré-amplificador
  cortada; plástico antiestático de proteção de HD externo 3,5".
- **Universais (Salvation Data, AliExpress, impressos em 3D)** — kit com
  vários tamanhos; **não usar a peça de ferro do kit para fazer a
  separação com força — quebra a cabeça**.
- **HDD Surgery (Sérvia)** — melhor do mercado, aço cirúrgico; kits WD e
  Rosewood (SIA 2.5 Slim 7); Rosewood não aceita improviso caseiro; muito
  caras.
- **HDDOR Head Swap (chinês, cópia da HDD Surgery, custo-benefício)** —
  kit Seagate RAMP 7 3,5" para 1–5 pratos; demonstração ST4000DM000 (4 TB,
  3 pratos, 6 cabeças); fluxo: ponto de fixação → conjunto até as cabeças
  → pino de proteção → remover super-imã (o limitador está nele) →
  parafusos do pré-amplificador → contatos → parafuso inferior (atuador
  apoiado fora do estacionador) → puxar o atuador com firmeza e rapidez;
  cabeças 0–5 todas presentes; ferramenta aprovada.
- **Er-Tools** — kits de plástico de qualidade muito superior a impressos
  3D comuns; baratos; kit para Rosewood funciona bem.
- **HDDHT (Dolphin Lab; também DR Tools/Hidcombe Tools)** — fabricante
  não recomendado em geral, mas a ferramenta de aço com miolos trocáveis
  é opção econômica (um trocador serve para vários modelos 2/4/6
  cabeças); torque do miolo tem que ser exato — treinar muito em HD
  sucata/doador.
- **Apextools — NÃO recomendado** — material parece alumínio, entortou
  ao cair da cabine, dentes sensíveis, veio desalinhada, nunca entrou
  corretamente no prato. Exceção: ferramenta de transplante de prato por
  sucção (pedal) parece boa — **não testada por ele, só vista em vídeo**
  [fonte única, não testada].

## Peças doadoras

- PCB doadora nem sempre precisa do mesmo part number; peças internas
  como estacionador/limitador podem ser padrão (ex.: ST-250DM000 e
  ST-500DM000 provavelmente têm o mesmo estacionador —
  **[fonte única]**, hipótese do instrutor, não demonstrada).
- **Conjunto de cabeças precisa de HD exatamente igual ("irmão gêmeo")**
  — todos os códigos da etiqueta iguais, exceto data de fabricação e
  serial. Guia de doadores: modelo e firmware em vermelho (não pode
  diferir), data code em laranja (pode ser próximo), site code em amarelo
  (pode variar).

## Head swap — procedimentos por cenário

### 2,5" com separadores caseiros (Toshiba 500 GB, 2 pratos, 4 cabeças)

Vídeo sem cortes, sem cabine ligada, sem remover a PCB inferior.
**Atenção à borrachinha do contato do pré-amplificador: pode ficar na
HDA e duplicar quando vier o atuador doador → sem contato.**
Separadores 100% alinhados, sem encostar no slider (encostou = perdeu as
cabeças); remover o torque do parafuso inferior segurando firme; instalar
o atuador doador orientado pelo parafuso central; super-imã com cuidado
para não amassar o voice coil; fechar a tampa em cruzamento; teste na
RapidSpar: rotação normal, HD reconhecido; 2 cabeças é muito mais fácil
que 4.

### 3,5" com separador profissional (WD, 1 prato, 2 cabeças)

HDD Surgery vem em pares (paciente + doador); remover o super-imã com
alicate + alavanca — evitar a ferramenta removedora de imã; sem parafuso
inferior neste modelo — remover o atuador com pinça reta, vertical e
uniforme; parafusos sempre com a pinça segurando (se cair no prato,
perde o caso); doador pode servir para 2º ou 3º caso se guardado direito.

### Nível hardcore — Seagate Slim ST1000LM035 ("o HD mais temido")

O HD mais vendido da Seagate, "epidemia no mercado"; sem tampa superior
com parafusos, só adesivo de vedação; qualquer impacto ou acúmulo de
setores realocados trava a firmware. Segredos: cortar o adesivo com
estilete; parafuso central abre com pentalobe 1.2×25 mm; **retornar o
parafuso central ANTES de mexer no atuador** (ele dá sustentação à
cabeça); remover o flat um pouco para fora; instalar a ferramenta HDD
Surgery exata (1 prato, 2 cabeças) no último pino do atuador; **não
empurrar a ferramenta até o limite** (danifica um flat no atuador);
colocar a ferramenta sobre os pratos até o limite para remover o
estacionador; ~18 min de processo; teste: rotação normal, LED verde,
reconhecido.

### Sem estacionador (Maxtor antigo, cabeça próxima ao motor)

Ferramenta universal com miolos trocáveis (~500 euros por ferramenta
dedicada por modelo — preço de época); torque exato é crítico — testar a
entrada/saída na mídia várias vezes; fechar em cruzamento.

## Análise e limpeza das cabeças; transplante de prato

- **Análise das cabeças — ferramenta HDD Lab:** suporte articulado para
  segurar o atuador com as mãos livres e analisar no microscópio.
- **Limpeza das cabeças** — álcool isopropílico 99,9% + microbrush
  (pincelzinho de cosmético); passar levemente próximo aos sliders, sem
  tocar muito; treinar sempre em HD doador/estoque, nunca no paciente;
  banheira ultrassônica não é aconselhada para iniciantes.
- **Transplante de prato magnético** — raro; necessário quando slider
  sumido não está na HDA, HDA torta, ou motor parado. Ferramenta do kit
  Salvation Data/AliExpress (alumínio) **NÃO funciona — não comprar/usar**.
  Recomendadas: Apex Tool de sucção por pedal (**não testada**, só vista
  em vídeo) e HDD Lab (adesivo próprio que cola numa área sem dados,
  próxima ao motor). Antes de remover o prato: remover o anel de
  proteção do motor (alguns modelos WD Slim só saem com ferramenta
  específica — consultar o site da HDD Surgery).

## Segredos de física (3)

1. **Seagate, Pre-AMP** — Data Code (converter para data de fabricação)
   ajuda a achar o mesmo lote; **o número/tipo do pré-amplificador faz
   total diferença para compatibilidade das cabeças** — obtido via
   hardware ou via terminal; sites como Donor Drives já informam o
   Pre-AMP.
2. **WD, capacidade maior→menor** — na WD, doador de capacidade MAIOR da
   mesma família pode ser compatível com paciente de capacidade menor
   (ex.: paciente WD5000BPVP-80HXZTO 500 GB, doador 750 GB funcionou;
   1 TB pode servir para 750/640/500 GB); o inverso não vale; manter o
   código-referência na segunda parte do modelo (ex.: HXZ).
3. **Campo magnético** — HD clicando, troca de cabeças resolve o
   barulho/sincronismo mas o HD continua sem reconhecer → levar também o
   estacionador + super-imã superior e inferior do doador (todo o
   conjunto) e testar.

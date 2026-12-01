# Perícia digital — referência separada

> **DELIMITAÇÃO — LEIA ANTES DE USAR ESTE DOCUMENTO**
>
> Este documento **não faz parte da skill de recuperação de dados**. Ele
> resume o Módulo 11 do curso, que ensina outro ofício: **perito judicial
> / assistente técnico** (ISO ABNT 27037, cadeia de custódia, laudo).
> Misturar perícia com recuperação cria risco real: um procedimento
> forense mal aplicado pode invalidar prova ou, no caso de celular,
> infringir a lei.
>
> Os procedimentos de **preservação** (hash, bloqueio de escrita, imagem)
> coincidem com a recuperação e já estão na skill principal — use os da
> skill principal. O resto deste documento é só referência sobre o que a
> perícia envolve, **não um guia para executar perícia**.
>
> **Não use este documento para:** recuperar celular de terceiro sem
> autorização; produzir laudo; atuar como perito ou assistente técnico
> sem a qualificação e a nomeação adequadas.

## Alertas legais (do próprio curso)

- **Recuperação de celular só com autorização adequada:** pais de menores
  de 18 anos com termo assinado; empresa com advogado em processo; ordem
  judicial. **Nunca casos de traição** (cônjuge querendo ver o celular do
  outro — pode infringir a lei se o dispositivo não for do solicitante).
- **Cadeia de custódia:** documentar cada passo, hashes iguais
  antes/depois, bloqueador de escrita. 1 bit perdido muda o hash e pode
  perder o processo.
- **Perito judicial vs assistente técnico:** papéis distintos, com
  nomeação e responsabilidade próprias.

## O que o módulo cobre (resumo, não procedimento)

- **Nagy (STW Brasil, Mackenzie, Academia de Forense Digital)** — ISO
  ABNT 27037; bloqueador de escrita; FTK Imager 4.3.0.18; imagem RAW/DD
  bit a bit; data carving; perito judicial vs assistente técnico.
- **Renan Cavalheiro (AFD, Itaú)** — MBR 512 bytes, tabela de partições
  nos últimos 64 bytes, 16 bytes/partição, little-endian, LBA 2048×512 =
  1.048.576, VBR, HxD, reconstrução manual de partição; Autopsy
  insuficiente sozinho (ex.: histórico do Chrome).
- **Marcelo Lau (Data Security, FIAP)** — ISO 27001/27037, cadeia de
  custódia, primeiro respondedor, laudo em bom português, maioria dos
  ilícitos é insider.
- **Leandro Morales (STW, celular chip-off)** — chip-off de celular
  (ISP/chip-off), eMMC BGA, wear leveling + garbage collector, iOS com
  criptografia por arquivo desde o iPhone 3, Android novo idem. Caso
  Samsung GT-I9192 formatado: chip removido com estação de ar, leitor
  USB, FTK Imager, Cellebrite Physical Analyzer — recuperou 231 ligações
  deletadas, SMS, 157 e-mails, chamadas de WhatsApp com vídeo, via
  carving.
- **Marcos Monteiro (MM Forense, 54 min, caso "pilantra" demitido em
  06/05/2021)** — FTK Imager (root/órfãos/unallocated, data de criação da
  MFT = data da formatação), PhotoRec (JPG/PNG/BMP/DOC), R-Studio (MFTs
  antigas de 15/02/2005 e 04/05/2020), NTUSER.DAT + RegRipper plugin
  recent-docs ("fórmula secreta.docx", eMule), Prefetch + WinPrefetchView
  (eMule), known.met (eMule MetViewer), HxD: JPG FFD8...FFD9 (reparou
  cabeçalho zerado), DOCX = ZIP 50 4B 03 04, core.xml com metadados
  (criado 05/05/2021 15:18, impresso 16:05, proprietário da empresa),
  busca por "picles" no document.xml, hash MD5 com FSUM para identificar
  arquivo sem nome entre 43, spool `C:\Windows\System32\spool\PRINTERS`
  (.SPL/.SHD) + SPLView para reimprimir a fórmula.

## Se precisar de perícia de verdade

Contrate ou indique um perito judicial / assistente técnico qualificado,
com nomeação no processo. Esta skill não substitui essa figura.

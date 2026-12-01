# Recuperação lógica

Toda a parte lógica é utilizável sem comprar hardware especializado, no PC
que o usuário já tem. Método forense NIST SP 800-86: preservação em todas
as etapas (aquisição → exame → análise → laudo).

## Fundamentos

- **Hash** — MD5/SHA-1/SHA-256; gerar hash do disco antes e depois de
  qualquer procedimento; FTK Imager gera MD5+SHA-1 automaticamente.
  Hash é a prova de que nada foi alterado (o "RG/CPF digital" da prova).
  Em processo judicial, documentar + hashes iguais antes/depois.
  [2+ fontes]
- **Blocos de alocação** — setor 512B; cluster 512B–64K; FAT12/16/32,
  NTFS; MFT + `$MFTMirr`, `$LogFile`, `$Volume`, `$AttrDef`, `.` (root);
  file slack = resto do último cluster, pode conter dados apagados.
  [2+ fontes]
- **Bloqueio de escrita do Windows** —
  `HKLM\SYSTEM\CurrentControlSet\Control\StorageDevicePolicies`, DWORD
  `WriteProtect`: 1 = liga, 0 = desliga; remover e reinserir o
  dispositivo. Alternativa sem hardware (Tableau/FR-100). [2+ fontes]

## Fluxo padrão

1. **Preservar:** bloqueio de escrita + imagem RAW/DD com hash.
2. **Escolher a ferramenta pelo cenário** (tabela abaixo).
3. **Recuperar na imagem**, nunca no original.
4. **Hash depois** e comparar com o hash de antes.

## Ferramentas

### FR-100 (duplicador hardware)

- Porta source read-only + porta target; modos copy / compare /
  copy+compare / erase (erase só no target); utilities: Show Disk Info,
  Update System; setup: Copy Area, Skip, Error, Language (EN/CN).
- Ligação ao PC via USB só para leitura (Windows não altera).
- Recomendado: copy+compare.

### FTK Imager (AccessData, grátis)

- Add Evidence (physical / logical / image / pasta); imagem RAW/DD
  (fragmento 0 = arquivo único); MD5+SHA-1; mount read-only ou writable
  (writable usa cache — se apagar o cache, perdem-se as alterações).
- **Captura de RAM** com FTK Imager Portable no pendrive — **não
  desligar máquina com ransomware** (a chave pode estar na RAM).
- Arquivo apagado perde a 1ª letra do nome (aparece com "!"); file slack
  e offsets em hex. [2+ fontes]

### Paladin (Sumuri, grátis com cadastro, v7.04, ISO bootável, modo forense)

- Só o disco do Paladin é RW; demais discos read-only por padrão.
- Toolbox: Imager (RAW/DD/VMDK/DMG...), conversão de imagens, Finder
  (busca por palavra-chave), Disk Manager (montar RO/RW, wipe, formatar
  NTFS), Network (SMB/NFS); arsenal: antivírus, carving, DB, cripto,
  diff, FS, forense, hashing, hex editor, imagem, internet, log, e-mail,
  malware, memória, mensagens, metadados, mobile, rede, senhas, fotos,
  playlist, lixeira, relatórios, redes sociais, esteganografia,
  thumbnails, timeline; screenshot tool; relatório com hashes.

### R-Studio (R-Tools, pago)

- Scan; partições reconhecidas + RAW; probabilidade de recuperação por
  cores; preview; hex editor com find; salvar scan; criar região; RAID
  virtual; acesso remoto via agente (senha + porta).
- **Atenção:** o R-Studio sinaliza SMART errado (ex.: amarelo em contador
  zerado; "saudável" com 140 setores realocados) — para diagnóstico de
  saúde usar o PC3000 Disk Analyzer. [2+ fontes]

### UFS Explorer (SysDev, pago, mais caro que o R-Studio)

- Forte em VMs: abre VMDK e mostra estrutura de arquivos/ext4 (o
  R-Studio só traz RAW de VMDK); scan for lost data; salvar scan; preview;
  filtros para salvar (ex.: só JPG). Exemplo: VMDK Metasploitable,
  `.bash_history` recuperado.

### HDD SuperClone (Live CD Linux)

- Soft reset / hard reset para bad blocks (recurso de PC3000/MRT em
  software); projeto + source + destination.
- **Cluster size deve igualar o setor físico** (ex.: config 128 vs setor
  512 → imagem zerada).
- Clonagem reversa (do fim para o início) se o início tem bad blocks;
  max skips; comandos auxiliares.

### DMDE (dmde.com, versão free)

- Enxuto, dicas interativas, full scan, log de scan, LBA+offset por
  arquivo, assinaturas (PDF `%PDF` = 25 50, PNG = 89 50 4E 47).
- **Não permite renomear/apagar** (bom para forense); mostra atributos
  (cluster, datas, archive).

### Active File Recovery (+ Active Disk Editor)

- QuickScan (sistema de arquivos) → SuperScan (bloco a bloco,
  Win/Mac/Linux/Unix + assinaturas) → Last Chance (só RAW, sem pastas);
  Virtual Disk Array (RAID 5 com 3 discos).
- **Active Disk Editor grava hex direto no disco — perigoso**, só com
  imagem.

### Reclame File Recovery / RAID Recovery (reclame.com)

- File Recovery: scan grátis, salvar bloqueado na trial; Standard e
  Ultimate com preços de época (ver `ferramentas-e-precos.md`).
- RAID Recovery (grátis para montar): monta RAID 5 com disco faltando
  via paridade (ex.: 2 discos de ~80 GB, volume lógico de 136 GB).
- Fluxo: imagem RAW de cada disco → montar array → escanear com o File
  Recovery → salvar.

### PC3000 Disk Analyzer (ACE Lab, utilitário avulso)

- View SMART (Raw Read Error Rate, Seek Error Rate, Reallocated Sector
  Count, Spin Up Time, Start/Stop Count, Current Pending Sector Count,
  ID 5 etc.); testes de leitura/gravação/verificação/RAM; Time Map
  (latência por setor; **>20 ms = ruim**); Defect List (salva .txt);
  parar no 1º erro para não estressar a mecânica; erro mapeado por LBA.
- Mais confiável que o R-Studio para saúde do disco.

### RAW Image Viewer (grátis)

- CR2/NEF/CRW/RAF/DNG/ARW; cliente típico: fotógrafos/estúdios; preview
  + salvar como JPEG (com perda); mostra dimensões/EXIF (ex.: Nikon
  D7200, ISO 100).

### Autopsy (open source, grátis)

- Criar caso; ingest modules (keyword search: telefone/IP/cartão;
  detecção de criptografia por entropia ~7.5); timeline (escala
  log/linear); deleted files (marcados com cruz); Extract File + hash +
  metadados (criação/modificação/acesso); MBR visível em hex;
  snapshot/relatório para laudo.
- **Limite:** sozinho não traz tudo (ex.: histórico do Chrome) — é
  preciso ir ao baixo nível (ver `pericia-referencia.md`). [2+ fontes]

## DVR — ferramenta certa é a dedicada

- Retirar o HD do aparelho (não usar os cabos do DVR); **nunca
  formatar** (o Windows pede para particionar — cancelar); sistema de
  arquivos proprietário (ex.: DHFS 4.1, H.264, JPEG).
- **DVR Examiner (licença demo):** detecta o FS, escaneia clipes por
  data (ex.: 14.493 clipes, acessíveis vs inacessíveis), preview por
  frame, export por faixa de data.
- FTK/R-Studio/UFS só servem para imagem ou RAW limitado (R-Studio
  achou ~7 mil arquivos RAW e 1 vídeo com preview).

## Caso real — RAID (Dell PowerEdge)

8 discos SCSI, controladora Adaptec, DLT VS-160; slot 5/canal 1 com
defeito + erro de memória. Boot Paladin forense via USB → Disk Manager →
monta o volume lógico read-only → acha SQL Server (13 GB, depois 26–27 GB
totais) → formata HD 4 TB NTFS "UTI RECUPERADO", monta RW, copia via USB
2.0 (lento). **Lição: mesmo com controladora/array degradado, o SO live
enxerga o volume lógico.**

# Ransomware e destruição segura

## Ransomware

Ransomware não é vírus, é criptografia — sem mágica.

- **NoMoreRansom + ID Ransomware** — primeiros recursos: identificar a
  variante e verificar se existe descriptografador público conhecido.
  (Nomes transcritos errados pelo Whisper como "NoMoreHandsome /
  IDHandsome" — corrigido.) No ID Ransomware, suba o bilhete de resgate
  (.txt deixado pelo atacante) ou um arquivo criptografado de exemplo —
  o site responde se já existe descriptografador ("vacina") para aquela
  variante.
- **Guardar os arquivos criptografados e rechecar depois.** Se não há
  descriptografador hoje, pode haver amanhã: descriptografadores novos
  surgem todos os dias, e as empresas de recuperação guardam os arquivos
  do cliente e avisam quando sai a solução. Não apague os arquivos
  criptografados por falta de solução imediata.
- **Shadow Copy** — verificar cópias de sombra do Windows. **Ressalva:**
  ransomwares mais recentes atacam/apagam o Shadow Copy — verifique, mas
  não conte com ele; se não houver nenhuma data disponível, essa via
  está fechada.
- **Espaço não alocado** — arquivos podem sobreviver no espaço não
  alocado do disco.
- **Chave na RAM** — se o servidor não foi desligado, a chave pode estar
  na memória: capturar a RAM antes de desligar (FTK Imager Portable).
- **Chave offline tem mais chance de vacina que online.**
- **Não pagar nem intermediar resgate** (= associação ao crime).
- **Backup testado** — a única defesa real é backup que já foi testado
  na restauração.

> **Sobre o GandCrab:** a aula de ransomware cita chaves de
> descriptografia do GandCrab num PDF do FBI ("GandCrab-Master-Decryption-
> Keys-FLASH.pdf"). Esse PDF é criptografado com senha e **não foi lido**
> — as chaves não estão acessíveis aqui e esta skill **não afirma
> tê-las**. Para GandCrab, o caminho é o NoMoreRansom / ID Ransomware,
> como para qualquer outra variante.

## Destruição segura de dados (LGPD)

- **Máquina HD-T1** — perfuração mantendo etiqueta/estrutura para
  comprovação.
- **Wipe/sanitização por software** — várias passadas de zeros.
- **RapidSpar e FR-100 fazem sanitização.**
- Caso citado no curso: ~500 dispositivos; HDs SAS corporativos 300/900
  GB, fitas 1,5–3 TB.

## CD/DVD

Polimento da camada protetora; kits simples + JFJ EZ Pro (raro). O
problema do CD/DVD é ranhura: polir a camada protetora devolve o acesso
do laser à gravação. **Limite: CD trincado ou quebrado não tem
recuperação** — só ranhura na camada protetora se resolve com polimento.

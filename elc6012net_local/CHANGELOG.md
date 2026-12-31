# Changelog

## 1.3.1

- O log mostra o que a central respondeu ao **Silenciar sirene**.

## 1.3.0

- Novo botão **Silenciar sirene**: para a sirene sem desarmar o alarme nem desligar a cerca.

## 1.2.2

- Relê os eventos novos da central a cada reconexão, mesmo nas quedas de segundos.
- Log de status com os campos `bypass` e `flags`, para identificar o sinal de cerca disparada.

## 1.2.1

- Lê o histórico inteiro da central (antes parava na segunda página).
- Disparo da cerca (código 131) aparece em texto em **Último evento**.

## 1.2.0

- Novo sensor **Último evento**, com os últimos 20 eventos no atributo `eventos`.
- Lê o histórico da central ao iniciar, ao reconectar depois de uma queda e quando muda
  choque, alarme ou disparo. Assim aparece o que aconteceu com ela fora do ar.

## 1.1.1

- Uma conexão nova na porta 9009 só substitui a da central depois de mandar um frame
  válido do protocolo. Antes, qualquer conexão (verificação de saúde, varredura de
  rede) derrubava a central.
- Removida a verificação de porta do watchdog adicionada na 1.1.0: ela abria
  conexões na 9009 e derrubava a central a cada verificação.

## 1.1.0

- Código do relay incluído no App (antes era baixado da branch `main` na hora da
  montagem; agora cada versão do App corresponde a um código fixo).
- Novo sensor **Sinal Wi-Fi** (dBm, diagnóstico).
- Alarme mostra só **Armar** (ausente): a central tem um único modo de arme.
- Inicia no boot por padrão.
- Ícone, logo e traduções das opções.

## 1.0.4

- Libera a sessão de controle presa na central (resposta `f0 f0 01`), causa da recusa
  `0x21` nos comandos depois de uma reconexão.
- Encerra a sessão ao parar o App.

## 1.0.3

- Espera a central confirmar a sessão antes de enviar o comando.
- Log do frame bruto nas recusas.

## 1.0.2

- Detecta queda da conexão com a central (erro ou 60 s sem dados) e deixa as entidades
  indisponíveis.
- Não reenvia comando para um estado em que a central já está.
- Horário em cada linha do log.

## 1.0.1

- Confirmação (`f0 fd 00`) tratada como sucesso; conferência pelo status com reenvio.
- Hora enviada à central no fuso do Home Assistant.

## 1.0.0

- Primeira versão.

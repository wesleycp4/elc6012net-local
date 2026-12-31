# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).
Versões dos Apps do Home Assistant entre parênteses.

## 2026-12-31 — App Local 1.3.1, App Híbrido 0.3.1

### Alterado
- O log mostra a resposta da central ao **Silenciar sirene** (`[SIRENE]`), porque esse
  comando não muda o status.

## 2026-12-31 — App Local 1.3.0, App Híbrido 0.3.0

### Adicionado
- Botão **Silenciar sirene** no Home Assistant (`40 19`): para a sirene sem desarmar.
  O efeito com a sirene tocando ainda não foi verificado 🟡.

## 2026-12-31 — App Local 1.2.2, App Híbrido 0.2.4

### Alterado
- Histórico relido a cada reconexão, só até a página sem novidade: um evento numa queda
  curta também aparece.
- Log de status mostra o bypass e os bytes 30 e 31 crus (`flags`). No disparo da cerca um
  bit ainda não identificado de um deles (ou do bypass) fica ligado por alguns minutos.

## 2026-12-31 — App Local 1.2.1, App Híbrido 0.2.3

### Corrigido
- O histórico era lido só até a segunda página: a central leva ~5 s para responder cada
  uma e o relay esperava 3 s. Agora espera até 15 s.

### Adicionado
- Código 131 (perímetro) em texto: **Disparo da cerca** / **Cerca normalizada**.
- Registros do histórico não reconhecidos aparecem no log.

### Confirmado no equipamento
- Leitura do histórico e ordem dos campos do registro.

## 2026-12-31 — App Local 1.2.0, App Híbrido 0.2.2

### Adicionado
- Sensor **Último evento**, com os últimos 20 eventos no atributo `eventos`. Continua
  visível com a central fora do ar.
- Leitura do histórico da central (`39 00`) ao iniciar, ao reconectar depois de mais de
  45 s sem dados e quando muda choque, alarme ou disparo: recupera o que aconteceu
  enquanto o relay não via a central (só no modo local).
- Eventos em texto no log (`[HIST]`), com o código. Energia elétrica (301) e bateria
  (302, 309, 311) seguem a norma Contact-ID e **ainda não foram vistos nesta central** 🟡.

## 2026-11-19 — App Local 1.1.1, App Híbrido 0.2.1

### Corrigido
- Conexão nova na porta 9009 só substitui a da central depois de um frame válido do
  protocolo; varreduras e verificações de saúde não derrubam mais a central.
- Removida a verificação de porta do watchdog (1.1.0), que derrubava a central.

## 2026-11-19 — App Local 1.1.0, App Híbrido 0.2.0

### Alterado
- Modo híbrido unificado na branch `main`, marcado como não validado
  (`stage: experimental` no Supervisor). A branch `experimental` deixa de ser usada.
- O código do relay passa a ir dentro de cada App (`<app>/app/`, copiado de `relay/`
  por `scripts/sync_apps.py`). Antes o Dockerfile baixava o código da branch na hora
  da montagem, então a versão do App não garantia o código instalado.
- Alarme anuncia só "armar ausente" no HA (a central tem um único modo de arme).
- App Local: inicia no boot por padrão.

### Adicionado
- Sensor **Sinal Wi-Fi** (dBm, diagnóstico).
- Ícone, logo, README, CHANGELOG e traduções (pt-BR, en) das opções em cada App.
- Testes automatizados (protocolo, ponte MQTT, relay contra central simulada) e CI
  (ruff, testes, lint dos Apps, hadolint, shellcheck).
- Modelos de issue, `SECURITY.md` e Dependabot para as GitHub Actions.
- Documentação: gravar o IP no firmware para não depender de DNS/internet (🟡 não
  testado).

## 2026-11-19 — App Local 1.0.4, App Híbrido 0.1.5

### Corrigido
- **Causa real da recusa `0x21`** (choque não ligava pelo HA): depois de uma reconexão
  sem a central reiniciar, a resposta da abertura de sessão vinha `f0 f0 01` — a
  sessão da conexão anterior ficava presa e a nova só lia status. Agora o relay
  encerra a sessão com `f0 f1` ao parar e, ao receber código diferente de `00`,
  encerra e reabre a sessão uma vez por conexão.

## 2026-11-19 — App Local 1.0.3, App Híbrido 0.1.4

### Corrigido
- O comando passa a ser enviado só depois de a central confirmar a reabertura da
  sessão (`f0 f0`), com até 3 s de espera, em vez de uma pausa fixa de 150 ms.

### Adicionado
- Log do frame bruto nas recusas e do código de resposta da abertura de sessão.

## 2026-11-18 — App Local 1.0.2, App Híbrido 0.1.3

### Corrigido
- Queda da conexão com a central não era detectada: o relay seguia como conectado, o
  HA mostrava o último estado e um comando seguinte derrubava a thread com
  `BrokenPipeError`. Agora qualquer falha de envio/recepção, ou 60 s sem dados da
  central, encerra a conexão e marca o dispositivo como indisponível até a central
  reconectar.
- Arme/desarme/choque para o estado em que a central já está não é mais enviado (a
  central recusava com `0x21` e o relay reenviava duas vezes).
- Recusa `0x21` em arme/desarme/choque passa a ser conferida pelo status, sem
  reenvio duplicado.

### Adicionado
- Horário em cada linha do log.

## 2026-11-17

### Adicionado
- Alteração do endereço do servidor no firmware do módulo Wi-Fi (ESP8266):
  `tools/patch_server.py` e guia em `docs/firmware.md`. A central passa a conectar no
  relay sem nenhuma configuração de rede.
- `docs/instalacao.md`, reunindo as formas de levar a central até o relay e a
  instalação do relay.
- Referência técnica do firmware (partições, formato de imagem, endpoints).

### Alterado
- Documentação reorganizada: `docs/redirecionamento.md` e `docs/firmware-dump.md`
  incorporados em `instalacao.md` e `firmware.md`.
- Documentada a detecção intermitente de zona aberta com a central desarmada.

## 2026-11-16 — App Local 1.0.1, App Híbrido 0.1.2

### Adicionado
- Eventos `10 b2` decodificados (Contact-ID): arme/desarme, disparo, pânico, PGM,
  programação alterada, fim de sessão.
- Opção `--tz` no relay (hora local enviada à central).
- App Híbrido: opção `inject_session`.

### Corrigido
- `f0 fd 00` passou a ser tratado como confirmação, não como recusa.
- Arme/desarme/choque conferidos pelo status, com reenvio se o estado não mudar.
- Modo híbrido não repassa mais à nuvem as respostas dos comandos locais.

### Confirmado no equipamento
- Controle, status, bypass, pânico, PGM e integração MQTT.
- O endereço do servidor não existe na memória de configuração da central.
- A central alterna entre as portas 9009 e 8080 ao reconectar.

## 2026-11 — App Local 1.0.0, App Híbrido 0.1.0

### Adicionado
- Especificação do protocolo central ⇄ nuvem (`PROTOCOL.md`).
- Relay local com painel web e ponte MQTT para o Home Assistant.
- Apps do Home Assistant (Local e Híbrido).
- Ferramentas de captura e decodificação (`tools/`).

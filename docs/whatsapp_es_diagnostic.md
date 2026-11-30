# Diagnóstico do Embedded Signup — nosso código × bloqueio da Meta

Somente leitura. Nada de cookies, tokens, telefones ou dados de pacientes nos registros.

## Revisão do código (17/11/2026)
Comparado com a documentação oficial (implementação v4/v5, coexistence):

| Item | Nosso `web/whatsapp-connect.html` | Doc oficial | Resultado |
|---|---|---|---|
| SDK | `connect.facebook.net/en_US/sdk.js`, async defer, crossorigin | igual | OK |
| `FB.init` | appId do servidor, `xfbml:false`, `version` = `WHATSAPP_GRAPH_API_VERSION` | `version` = Graph mais recente (doc cita v27.0) | Valor em produção não lido (secret). Não explica o bloqueio |
| `FB.login` | `config_id`, `response_type:'code'`, `override_default_response_type:true`, `extras:{setup:{},version:'v5'}` | igual, sem `version` em `extras` na doc pública | `version:'v5'` não consta na doc pública; é a única diferença |
| Disparo | no `click` do botão | exige gesto do usuário | OK |
| Listener | checa origem `facebook.com`, `JSON.parse`, `type==='WA_EMBEDDED_SIGNUP'` | igual | OK |
| Eventos | trata FINISH, FINISH_WHATSAPP_BUSINESS_APP_ONBOARDING, CANCEL; resto = falha genérica | também há FINISH_ONLY_WABA, FINISH_GRANT_ONLY_API_ACCESS, ERROR | Lacuna só de diagnóstico: ERROR/CANCEL não registram `session_id`, `error_code`, `current_step` |
| Code | enviado ao servidor na hora (TTL 30 s) | igual | OK |
| Domínio/OAuth | domínio `https://lapelve.lucksrei.com/` e redirect `.../whatsapp-connect` conferidos no painel (16/11) | exigidos | OK |
| Flutter nativo | abre a mesma página no navegador do sistema (`LaunchMode.externalApplication`), sem WebView | — | Os 3 ambientes executam o MESMO HTML |

## Por que isto aponta para a Meta (e o que ainda não prova)
- A tela "Lucksrei não pode integrar clientes no momento" é desenhada pela Meta dentro da janela, ANTES de qualquer callback nosso.
- Reproduzida (17/11) com uma página estática do domínio, só `FB.init` + `FB.login`, sem nosso script, sem state, sem servidor, com a conta do dono e com uma conta externa. Sessions: `01a1e474-aa97-70b4-aef2-fde3ebb24b7b`, `01a1e492-ca80-73de-9c0c-b32929baec65`.
- NÃO descartado ainda: `extras.version:'v5'` e o `config_id` são comuns a todos os testes. Teste A abaixo isola o primeiro; o segundo só a Meta confirma (a configuração aparece como válida no painel).

## Matriz de testes (parar sempre na primeira tela da Meta)
Registrar por ambiente: ambiente, navegador/versão, última etapa alcançada, texto da tela, Session ID (canto inferior da tela da Meta), hora.

| Ambiente | Como |
|---|---|
| E1 Chromium automatizado | feito: bloqueio |
| E2 Chrome desktop | Teste B, no PC |
| E3 Chrome Android | Teste C no celular |
| E4 Safari iOS | Teste C no iPhone (se houver) |
| E5 App Flutter nativo | Teste D no celular |

### Teste B — Chrome desktop (conta do dono)
1. Abrir o La Pelve na web, Perfil → WhatsApp → Conectar (abre `lapelve.lucksrei.com/whatsapp-connect`).
2. (Opcional) F12 → Console, colar antes de clicar:
`addEventListener('message',e=>{try{const d=typeof e.data==='string'?JSON.parse(e.data):e.data;if(d&&d.type==='WA_EMBEDDED_SIGNUP')console.log('WA',d.event,d.data&&{step:d.data.current_step,code:d.data.error_code,sid:d.data.session_id})}catch(_){}})`
3. Clicar "Continuar com a Meta". Se aparecer "Você vinculou La Pelve anteriormente", clicar "Editar configurações".
4. PARAR na primeira tela posterior. NÃO escolher número, NÃO compartilhar contato, NÃO concluir. Anotar texto e Session ID. Fechar a janela.

### Teste C — Chrome Android / Safari iOS (conta do dono)
Mesmos passos 1, 3 e 4, abrindo `https://lapelve.lucksrei.com` no navegador do celular, entrando no La Pelve web e indo a Perfil → WhatsApp → Conectar. Se o navegador bloquear a janela, anotar "popup bloqueado" e permitir pop-ups para o site.

### Teste D — App Flutter nativo
Abrir o app, Perfil → WhatsApp → Conectar. O app abre o navegador do sistema; seguir 3 e 4. Voltar ao app e anotar o que a tela do La Pelve mostra (deve reler o estado: continua "conectado" com a conexão de teste).

### Teste A — sem `version:'v5'` — FEITO (17/11): bloqueio persiste; `version:'v5'` descartado.

### Teste B alternativo (Chrome normal, sem passar pelo app)
Em `https://lapelve.lucksrei.com/privacy`, F12 → Console, colar `document.body.innerHTML='<button id=t style=font-size:24px;padding:20px>TESTE</button>';window.fbAsyncInit=()=>FB.init({appId:'2811023262627717',xfbml:false,version:'v25.0'});var s=document.createElement('script');s.src='https://connect.facebook.net/en_US/sdk.js';document.head.appendChild(s);t.onclick=()=>FB.login(r=>console.log('cb',r&&r.status),{config_id:'4693096200923752',response_type:'code',override_default_response_type:true,extras:{setup:{}}})` e clicar no botão. Só funciona no desktop (celular não tem console).

## O que NÃO fazer em nenhum teste
Não desconectar a conexão de teste, não escolher/registrar número, não enviar mensagem, não clicar em "Sim, compartilhar minhas informações de contato", não usar a conta da Samara.

## Como ler os resultados
- Mesmo bloqueio em todos os ambientes → causa fora do cliente (Meta). Enviar relatório de bug com a matriz.
- Bloqueio só em um ambiente → investigar esse ambiente (popup/cookies de terceiros/versão do navegador).
- Tela de escolha (número novo × existente) em algum ambiente → o bloqueio depende do ambiente/conta; rever hipóteses.

## Resultados (17/11/2026)
| Ambiente | Resultado | Session ID |
|---|---|---|
| E1 Chromium automatizado | bloqueio | 01a1e474-aa97-70b4-aef2-fde3ebb24b7b, 01a1e492-ca80-73de-9c0c-b32929baec65 |
| Teste A (sem `version`, navegador embutido) | bloqueio | não capturado |
| Teste B (Chrome desktop Windows, Graph v25.0) | bloqueio | 01a1eb89-06a8-7166-b389-e964ae752d08 |
| Teste C (Safari iPhone físico, app em produção, conta do dono) | bloqueio | não capturado |
| Teste C (Safari iPhone, conta de terceira pessoa) | bloqueio | não capturado |
| Teste D (app nativo) | não executado; abre a mesma página no navegador do sistema | — |

- Falha de abertura no Safari iOS (nada abria, tela "Conectando"): **corrigida** em `5e6b850` (abertura no toque explícito). O bloqueio de onboarding **permanece**.
- Leitura: mesmo bloqueio em navegador, dispositivo, parâmetros do SDK e contas diferentes. Favorece restrição do lado da Meta; a causa exata **não está confirmada** (só a Meta pode confirmar).

## Reteste (30/11/2026) — bloqueio SUPERADO
Navegador do app, conta pessoal do dono + conta do dono no La Pelve (piloto). Nada vinculado, nenhum número digitado, nada enviado.
- Embedded Signup (config 4693096200923752): abriu "Conecte sua conta facilmente a Lucksrei" → Continuar → **"Adicione seu número de telefone do WhatsApp"** (BR +55, SMS ou ligação). Session ID `01a22bf6-7de5-704f-9359-c417e9b47c7f`. A tela "Lucksrei não pode integrar clientes no momento" (17/11) NÃO apareceu. Cancelado por nós; a página registrou "conexão cancelada".
- Painel (Casos de uso → Integração de Provedor de Tecnologia): carrega (sem erro 1007), "Agora você é um Provedor de Tecnologia", 2 de 2 etapas; Business Verification Aprovada; App Review aprovado.
- Configurador de cadastro incorporado: "Integridade — Sua empresa foi autorizada a continuar com a integração"; "Agora você pode usar este app na produção". Versão do cadastro **v4**, versão das informações da sessão 3, Tipo de recurso **Nenhum**.
- Business Verification: Verificada (04/10/2026). Aviso "WhatsApp needs more information" continua no portfólio (detalhe não abriu no painel).
- Access Verification: sem tela direta (`/<business>/access-verification/` dá "Página não encontrada"); último alerta do app segue "Em análise" (04/10). Não confirmado.
- Causa da mudança: não confirmada. Coincide com o item "Integridade" agora autorizado; não sabemos o que o liberou.
- Chamados 29569203806031459 e 29067602789565652: não localizados no painel de bugs (0 abertos); sem atualização verificável.
- Coexistence: a tela de número NÃO ofereceu "usar app WhatsApp Business existente". Hipótese (não testada): o `extras.version:'v5'` do nosso HTML não bate com a config em v4 / Recurso "Nenhum"; a doc oficial pede `featureType:'whatsapp_business_app_onboarding'`. Correção proposta, NÃO aplicada.

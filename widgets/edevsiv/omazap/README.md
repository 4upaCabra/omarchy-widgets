# OmaZap

## Português

**OmaZap** mostra as conversas não lidas do WhatsApp na tela inicial do
[Omalauncher](https://github.com/SimonSchubert/omalauncher), no estilo do widget oficial: iniciais do
contato, nome, última mensagem e hora. E duas coisas que o widget oficial não faz: **responder sem abrir o
app** e esconder as prévias num **modo privacidade**.

- **Um toque** na conversa abre um campo de resposta na própria linha — quando a notificação oferece
  resposta; senão, abre a conversa. Enter ou o botão ↑ envia pelo WhatsApp.
- **Dois toques** abrem a conversa no app.
- **✕** dispensa a notificação daquela conversa.
- **Modo privacidade**: só o remetente e o número de mensagens, sem prévia e sem resposta direta; um toque
  abre a conversa. O modo fica ligado entre reinícios.
- A **pílula da contagem** abre a lista em tela cheia; tocar no resto do tile não faz nada.
- O **cabeçalho** abre o WhatsApp.

O widget lê `android.notifications` — a gaveta de notificações — e responde pela ação de resposta da própria
notificação, o mesmo caminho do "Responder" do Android.

Não executa comandos nem usa shell, não instala pacotes e não acessa a rede: nada sai do telefone. Segue o
tema do telefone e aparece em português ou inglês, conforme o idioma.

**Sem foto de contato:** a notificação entrega só o ícone do app, não a foto do contato; por isso as
iniciais, com uma cor estável por contato. Conversa com as notificações desligadas no WhatsApp não aparece —
silencie a conversa em vez de desativar as notificações dela.

Precisa de **Omalauncher com OWL 19** ou mais novo, e da autorização de **acesso a notificações** do Android.

Código-fonte e documentação: https://github.com/edevsiv/OmaZap-widget

Licença MIT.

![Tile do OmaZap](preview.png)

## English

**OmaZap** shows the unread WhatsApp chats on the [Omalauncher](https://github.com/SimonSchubert/omalauncher)
home screen, in the style of the official widget: contact initials, name, last message and time. Plus two
things it doesn't do: **replying without opening the app** and a **privacy mode** that hides previews.

- **One tap** on a chat opens a reply field in the row itself — when the notification offers a reply action;
  otherwise it opens the chat. Enter or the ↑ button sends it through WhatsApp.
- **Two taps** open the chat in the app.
- **✕** dismisses that chat's notification.
- **Privacy mode**: only the sender and the message count, with no preview and no direct reply; one tap
  opens the chat. The mode stays on across restarts.
- The **count pill** opens the whole list full screen; tapping the rest of the tile does nothing.
- The **header** opens WhatsApp.

The widget reads `android.notifications` — the notification shade — and replies through the notification's
own reply action, the same path as Android's "Reply".

It runs no shell commands, installs no packages and uses no network: nothing leaves the phone. It follows
the phone's theme and appears in English or Portuguese, following the phone's language.

**No contact photos:** the notification only carries the app icon, not the contact's picture, so the widget
draws initials with a stable colour per contact. A chat with WhatsApp notifications turned off doesn't
appear — silence the chat rather than turning its notifications off.

Requires **Omalauncher with OWL 19** or newer, and Android's **notification access** permission.

Source and documentation: https://github.com/edevsiv/OmaZap-widget

Licensed under the MIT license.

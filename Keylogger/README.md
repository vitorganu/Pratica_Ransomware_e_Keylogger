# Keylogger Simulado em Python

## Sobre o projeto

Keylogger é um tipo de software que registra teclas digitadas em um dispositivo. Quando utilizado de forma maliciosa, pode capturar informações privadas, como mensagens, dados pessoais e credenciais. Por esse motivo, representa uma ameaça à confidencialidade e à privacidade do usuário.

Neste projeto, foi desenvolvido um exemplo educacional em Python para observar eventos do teclado e registrar os dados em um arquivo de texto, em um ambiente de teste próprio.

## Como foi feito

A implementação utiliza a biblioteca `pynput`, que permite observar eventos do teclado.

### `keylogger.pyw`

O script cria um listener para acompanhar os eventos de pressionamento das teclas. Quando uma tecla é identificada, o código tenta registrar seu conteúdo em um arquivo de texto.

O código trata alguns eventos especiais separadamente, como espaço, Enter, Tab, Backspace e Esc. Algumas teclas modificadoras são ignoradas por meio de um conjunto chamado `IGNORAR`.

Os registros observados durante o teste ficam no arquivo `log.txt`.

### `keylogger_email.py`

Também foi criado um segundo script para estudar uma possível integração com e-mail. Nele aparecem configurações de remetente, destinatário e senha, além da criação de uma mensagem e de uma rotina agendada com `Timer`.

**Limitação identificada:** a versão presente no repositório não conclui o envio do e-mail. Embora realize a conexão e a autenticação SMTP, o código não chama uma função de envio, como `sendmail`, nem registra uma confirmação de entrega. Portanto, o projeto demonstra uma tentativa de integração, mas não comprova o envio automático funcionando.

## Tecnologias utilizadas

- Python 3.
- `pynput`: observação de eventos do teclado.
- `smtplib`: conexão com servidor SMTP no experimento de e-mail.
- `email.mime.text`: criação do conteúdo da mensagem.
- `threading.Timer`: agendamento periódico utilizado no protótipo.

## Arquivos do projeto

| Arquivo | Finalidade |
|---|---|
| `keylogger.pyw` | Script de observação das teclas e gravação dos registros. |
| `keylogger_email.py` | Protótipo de integração dos registros com e-mail. |
| `log.txt` | Arquivo com registros obtidos durante o teste. |
| `teste.txt` | Texto utilizado como referência para o experimento. |
| `evidencias/` | Captura de tela do teste realizado. |

## Resultado e aprendizado

O arquivo `log.txt` contém um exemplo de texto digitado durante o teste, demonstrando que o script conseguiu registrar diferentes entradas do teclado. A captura de tela também registra uma ocorrência de erro relacionada ao acesso ao atributo `char` de uma tecla especial. Isso mostra que o tratamento de eventos do teclado precisa considerar que nem todos os eventos possuem o mesmo formato.

A prática ajudou a compreender como a captura de entrada pode representar um risco à privacidade e por que é importante controlar as permissões dos programas executados em um computador.

## Evidências

A captura abaixo mostra o ambiente de desenvolvimento, o arquivo de registro com o texto digitado durante o teste e uma mensagem de erro apresentada no terminal.

![Evidência do teste do Keylogger](evidencias/Captura%20de%20tela%202026-12-19%20223010.png)

O registro também pode ser consultado diretamente no arquivo [`log.txt`](log.txt).

## Prevenção e cuidados

- Não executar programas desconhecidos ou obtidos de fontes não confiáveis.
- Manter antivírus e sistema operacional atualizados.
- Verificar quais aplicativos têm permissão para monitorar entradas e utilizar recursos de acessibilidade.
- Evitar utilizar o computador com uma conta de administrador para tarefas comuns.
- Não inserir credenciais em dispositivos compartilhados ou não confiáveis.
- Utilizar autenticação em dois fatores sempre que possível.
- Realizar estudos desse tipo somente em ambiente próprio, controlado e com consentimento explícito.

## Observação de segurança

Este projeto é destinado exclusivamente ao aprendizado de Cibersegurança. A captura de teclas pode expor informações privadas; por isso, não utilize o código para monitorar outras pessoas ou dispositivos sem autorização. Os dados de teste devem ser fictícios e não devem conter senhas ou informações pessoais reais.

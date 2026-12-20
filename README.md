# Prática: Ransomware e Keylogger em Python

Este repositório reúne uma atividade prática desenvolvida durante o desafio da **DIO**, com foco no estudo de dois tipos de malware: **Ransomware** e **Keylogger**. O objetivo foi compreender, por meio de simulações controladas em Python, como essas ameaças funcionam, quais informações ou arquivos podem ser afetados e quais cuidados ajudam a prevenir esse tipo de ataque.

## Objetivos do projeto

- Entender o funcionamento básico de um ransomware e de um keylogger.
- Praticar conceitos de Python, manipulação de arquivos e bibliotecas externas.
- Observar os efeitos da criptografia e da captura de teclas em arquivos de teste.
- Conhecer riscos relacionados à confidencialidade, integridade e disponibilidade das informações.
- Registrar os testes e refletir sobre medidas de prevenção e defesa.

## O que foi desenvolvido

### 1. Simulação de Ransomware

Foi criado um exemplo que utiliza a biblioteca `cryptography`, por meio do recurso Fernet, para gerar uma chave e criptografar arquivos de teste. Também foi desenvolvido um script separado para descriptografar os arquivos utilizando a mesma chave. Ao final da simulação, o programa cria uma mensagem fictícia de resgate.

A atividade foi limitada à pasta `test_files`, criada para os experimentos. Dessa forma, os testes foram realizados com arquivos próprios e sem a intenção de afetar documentos reais.

### 2. Simulação de Keylogger

Foi desenvolvido um script em Python utilizando a biblioteca `pynput` para observar eventos de teclado e registrar as teclas em um arquivo de texto. O projeto também contém um segundo script que explora uma tentativa de integração com envio de registros por e-mail.

O registro de teclas representa um risco à privacidade, pois pode expor informações digitadas. Por isso, essa simulação deve ser executada somente em ambiente próprio, controlado e com consentimento explícito.

## Tecnologias e bibliotecas

- **Python 3:** linguagem utilizada no desenvolvimento dos scripts.
- **cryptography (Fernet):** recurso utilizado na geração de chaves e na criptografia e descriptografia dos arquivos de teste.
- **pynput:** biblioteca utilizada para observar eventos do teclado.
- **smtplib e email.mime:** módulos utilizados no script experimental de integração com e-mail.

## Estrutura do projeto

```text
Pratica_Ransomware_e_Keylogger/
├── README.md
├── Ransomware/
│   ├── README.md
│   ├── ransomware.py
│   ├── descriptografar.py
│   ├── chave.key
│   ├── LEIA ISSO.txt
│   ├── test_files/
│   └── exercucao/
└── Keylogger/
    ├── README.md
    ├── keylogger.pyw
    ├── keylogger_email.py
    ├── log.txt
    ├── teste.txt
    └── evidencias/
```

## Aprendizados

Com a atividade, foi possível praticar a leitura e gravação de arquivos, o uso de bibliotecas externas, a criação e utilização de chaves criptográficas e o tratamento de eventos do teclado. Além da parte de programação, o projeto ajudou a entender como ações aparentemente simples podem comprometer dados e privacidade quando utilizadas de forma maliciosa.

## Medidas de prevenção e defesa

Algumas medidas importantes para reduzir os riscos desse tipo de ameaça são:

- Manter o sistema operacional e os programas atualizados.
- Utilizar antivírus e firewall ativos.
- Fazer cópias de segurança periódicas e manter backups protegidos.
- Evitar executar arquivos e programas de origem desconhecida.
- Utilizar contas com permissões limitadas no dia a dia.
- Verificar permissões concedidas aos aplicativos, principalmente aquelas relacionadas ao teclado e à acessibilidade.
- Utilizar ambientes isolados de laboratório para estudar códigos potencialmente perigosos.
- Orientar os usuários sobre phishing, anexos suspeitos e engenharia social.

## Cuidados durante os testes

Este repositório tem finalidade **educacional**. Os experimentos devem ser realizados somente em arquivos de teste e em equipamentos próprios ou autorizados. Não utilize os scripts para acessar, monitorar ou modificar dados de terceiros.

A chave `chave.key` é necessária para recuperar os arquivos criptografados pelo exemplo. Ela deve ser protegida e mantida em local seguro. Se for perdida, os arquivos criptografados podem não ser recuperáveis.

## Evidências

As evidências de cada prática estão documentadas nas pastas correspondentes:

- [Evidências do Ransomware](Ransomware/README.md#evidências)
- [Evidências do Keylogger](Keylogger/README.md#evidências)

---

**Projeto desenvolvido como prática de estudos em Python e Cibersegurança — Desafio DIO.**

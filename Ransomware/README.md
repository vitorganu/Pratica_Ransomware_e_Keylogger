# Ransomware Simulado em Python

## Sobre o projeto

Ransomware é um tipo de malware que bloqueia o acesso aos dados da vítima, geralmente por meio da criptografia de arquivos, e exige algum tipo de pagamento para tentar fornecer a recuperação. Esse tipo de ameaça pode comprometer a disponibilidade e a integridade das informações de uma pessoa ou organização.

Neste projeto, foi desenvolvida uma **simulação educacional de ransomware** em Python. O teste utiliza somente arquivos criados para a atividade, armazenados na pasta `test_files`.

## Como foi feito

A implementação utiliza a biblioteca `cryptography`, com o recurso Fernet, para realizar a criptografia e a descriptografia dos arquivos.

O projeto foi dividido em dois scripts:

### `ransomware.py`

O script realiza as seguintes etapas:

1. Gera uma chave Fernet e salva essa chave no arquivo `chave.key`.
2. Carrega a chave gerada.
3. Percorre os arquivos existentes na pasta `test_files`.
4. Criptografa o conteúdo dos arquivos encontrados.
5. Cria o arquivo `LEIA ISSO.txt` com uma mensagem fictícia de resgate.
6. Exibe uma mensagem no terminal informando que a simulação foi executada.

### `descriptografar.py`

Esse script realiza o processo inverso:

1. Carrega a chave armazenada em `chave.key`.
2. Localiza os arquivos da pasta `test_files`.
3. Descriptografa o conteúdo utilizando a mesma chave.
4. Exibe uma mensagem informando que os arquivos foram restaurados.

### Arquivos de teste

A pasta `test_files` contém arquivos de texto criados para observar o resultado da criptografia e da recuperação. A chave gerada é armazenada separadamente no arquivo `chave.key`.

## Tecnologias utilizadas

- Python 3.
- Biblioteca `cryptography`.
- Fernet para criptografia autenticada com chave simétrica.
- Módulo `os` para percorrer diretórios e localizar arquivos.

## Como executar em laboratório

Instale a dependência:

```bash
python -m pip install cryptography
```

A partir da pasta `Ransomware`, execute primeiro a simulação:

```bash
python ransomware.py
```

Depois, para restaurar os arquivos de teste:

```bash
python descriptografar.py
```

**Importante:** execute somente em uma cópia dos arquivos de teste. O script de criptografia altera o conteúdo dos arquivos encontrados em `test_files`. Preserve a chave `chave.key`, pois ela é necessária para a descriptografia.

## Resultado e aprendizado

A prática demonstrou o efeito da criptografia sobre arquivos e a importância de proteger a chave utilizada no processo. Também permitiu observar que a recuperação depende da disponibilidade da chave correta.

O exercício reforça a importância de manter backups atualizados, controlar o acesso aos arquivos, utilizar soluções de segurança e evitar a execução de programas desconhecidos.

## Evidências

As imagens abaixo registram as etapas realizadas durante o experimento.

### Execução da criptografia

A captura mostra a execução do script `ransomware.py` no terminal e a mensagem apresentada ao final do processo.

![Execução da criptografia](exercucao/criptografar.png)

### Arquivos após a criptografia

A imagem apresenta a estrutura dos arquivos utilizados no laboratório após a execução da simulação.

![Arquivos utilizados no teste](exercucao/arquivos_criptografados.png)

### Descriptografia e restauração

A captura mostra a execução do script de descriptografia e o conteúdo de um arquivo de teste restaurado.

![Descriptografia e restauração](exercucao/descriptografar.png)

## Observação de segurança

Este código é exclusivamente didático. Não deve ser executado em diretórios pessoais, unidades compartilhadas ou equipamentos de terceiros. A mensagem de resgate é fictícia e faz parte da simulação; não existe cobrança ou serviço real de recuperação associado ao projeto.

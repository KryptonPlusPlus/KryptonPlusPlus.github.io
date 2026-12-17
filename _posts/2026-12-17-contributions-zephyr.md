---
layout: post
title: "Contribuições FLOSS para o Zephyr RTOS"
date: 2026-12-17 00:11:00 -0300
categories: floss
tags: [zephyr, rtos, embedded, open-source, c]
---

> **Disclaimer:** Este documento é um resumo prático do fluxo de contribuição no [Zephyr RTOS][zephyr]. Para detalhes completos e regras atualizadas, consulte sempre a documentação oficial.

## Passo a passo para contribuir no [Zephyr RTOS][zephyr]

### 1. Verificar issues e Pull Requests existentes

Antes de começar a codar, verifique no repositório se já existe alguma *issue* ou *Pull Request* (PR) tratando do mesmo problema ou funcionalidade para evitar trabalho duplicado.

### 2. Preparar o ambiente e atualizar o repositório

Ative o ambiente virtual do Python e carregue as variáveis do Zephyr:

```bash
source ~/zephyrproject/.venv/bin/activate
source ~/zephyrproject/zephyr/zephyr-env.sh
```

Garanta que sua branch `main` e os módulos gerenciados pelo `west` estejam atualizados (assumindo `upstream` apontando para o repositório oficial e `origin` para o seu fork):

```bash
# Atualizar a branch main local
git checkout main
git pull upstream main

# Atualizar sua branch de trabalho
git checkout working-branch-name
git rebase main

# Sincronizar os módulos (HALs, bibliotecas, etc.)
west update
```

Se for sua primeira contribuição na máquina, configure o Git com seu nome real e um e-mail válido (e-mails anonimizados como `@users.noreply.github.com` não são aceitos pelo CI):

```bash
git config user.name "Seu Nome Completo"
git config user.email "seu.email@exemplo.com"
```

### 3. Licença e cabeçalhos de arquivo

O Zephyr utiliza a licença [Apache 2.0][apache] (embora alguns módulos ou componentes importados utilizem outras licenças compatíveis).

Novos arquivos devem incluir cabeçalhos no padrão SPDX/REUSE. Exemplo para arquivos `.c`:

```c
/*
 * Copyright (c) 2026 Seu Nome <seu.email@exemplo.com>
 *
 * SPDX-License-Identifier: Apache-2.0
 */
```

### 4. Regras de commits

* **Separação por escopo:** Divida mudanças lógicas em commits distintos (ex.: SoC/DTS, drivers, placas, testes).
* **Título:** Formato `escopo: sub-escopo: resumo em minúsculas` com no máximo **72 caracteres**, seguido de uma linha em branco.
* **Corpo:** Obrigatório (commits sem corpo falham no CI). Explique *o que* mudou e *por quê*, mantendo as linhas com até ~75 caracteres.
* **Assinatura DCO (*Developer Certificate of Origin*):** Obrigatória em todos os commits via flag `-s`:

```bash
git commit -s
```

Exemplo de commit bem formatado:

```text
dts: arm: nxp: kinetis: add tpm nodes to kl25z

Add tpm0, tpm1, and tpm2 nodes to the KL25Z base devicetree and
configure the clock initialization in the SoC setup code to allow
PWM functionality using the kinetis-tpm driver.

Signed-off-by: Your Name <your.email@example.com>
```

> **Dica:** Na dúvida sobre qual prefixo usar no título, rode `git log --oneline -n 10 <caminho/da/pasta>` para ver como os commits recentes daquele subsistema foram escritos.


* **Uso de ferramentas de IA:** Quando ferramentas de IA forem utilizadas para auxiliar na contribuição, adicione a tag abaixo nos trailers do commit:

```text
Assisted-by: [Agent Name]:[Model Version] [Tool1] [Tool2]
```
### 5. Testes e validação local

Antes de realizar o commit, use o `clang-format` para ajustar a formatação do código C conforme o arquivo `.clang-format` do repositório:

```bash
# Para arquivos novos (formata o arquivo inteiro)
clang-format -i caminho/do/arquivo.c

# Para arquivos existentes (formata apenas as linhas alteradas após git add)
git clang-format
# Adicione --diff caso queria apenas ver onde está o problema, sem alterar ainda
```

Antes de abrir o PR, valide estilo de código, formatação de Devicetree, DCO e mensagens de commit com o `check_compliance.py` (exemplo checando os últimos 3 commits):

```bash
python3 scripts/ci/check_compliance.py -c HEAD~3..HEAD
```

Principais checagens executadas:
- **Identity (DCO):** Confirma se `Signed-off-by: Nome <email>` está presente e coincide com o autor do commit.
- **Commit Message:** Valida tamanho do título (até 72 caracteres), formato do prefixo e existência de corpo separado por linha em branco.
- **Code Style & Devicetree:** Verifica conformidade com o estilo de código do Zephyr (baseado no kernel Linux) e regras de DTS/Kconfig.

Execute também a suíte de testes relevante com o `twister`:

```bash
./scripts/twister -T tests/drivers/pwm -p frdm_kl25z
```

### 6. Envio e abertura do Pull Request

Envie sua branch para o seu fork e abra o PR no GitHub direcionado à branch `main` do Zephyr:

```bash
git push origin working-branch-name
```
### 7. Lidando com pedidos de revisão

Para manter o histórico de commits limpo e separado por escopo, evite empilhar commits novos como `"fix review comments"`. Em vez disso, aplique as correções diretamente nos commits originais:

- **Se a alteração for no último commit:**

```bash
git add <arquivo-alterado>
git commit --amend
```

- **Se a alteração for em um commit anterior da branch** (usando `fixup` para mesclar no commit certo):

```bash
# Verifique até qual log vai a sua alteração
git log --oneline -n 5

# Reorganize o histórico
git rebase -i HEAD~5
```

> **Nota:** Isso altera as informações do commit, como o `CommitDate`.

- **Atualize o Pull Request com segurança:**

```bash
git push --force-with-lease origin working-branch-name
```

> **Dica:** Rode toda a etapa de testes e validação local novamente antes de dar o push para garantir que o `rebase` não quebrou nenhuma regra de formatação ou de mensagem de commit.

[zephyr]: [https://docs.zephyrproject.org/latest/contribute/index.html](https://docs.zephyrproject.org/latest/contribute/index.html) "Contribuindo para o Zephyr"
[apache]: [https://github.com/zephyrproject-rtos/zephyr/blob/main/LICENSE](https://github.com/zephyrproject-rtos/zephyr/blob/main/LICENSE)
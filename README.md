# HomuraOS

Sistema operacional minimalista de 64 bits (`x86_64`) desenvolvido do zero em C e Assembly pela **HomuraOSTeam**, com foco em arquitetura limpa, controle direto de hardware e modularidade.

## Arquitetura e Stack

* **Arquitetura alvo:** x86_64 (Long Mode)
* **Linguagens:** C (`-ffreestanding`) e Assembly (NASM)
* **Build & Emulação:** GNU Make, GCC (`x86_64-elf-gcc` / `gcc`), QEMU

## Estrutura do Repositório

```text
HomuraOS/
├── boot/        # Rotinas de inicialização e transição para 64 bits
├── kernel/      # Núcleo principal, interrupções e gerenciamento base
├── drivers/     # Drivers de hardware (vídeo, teclado, disco)
├── include/     # Headers globais e definições de estruturas
├── userland/    # Espaço de usuário e camada de interface (UI)
├── LICENSE      # University of Illinois/NCSA Open Source License
└── Makefile     # Regras de compilação e execução no QEMU

(Nota: ajuste os nomes dos diretórios acima caso a árvore atual do seu repositório utilize outra organização).
Como Compilar e Executar
Pré-requisitos

Certifique-se de ter as ferramentas de desenvolvimento instaladas no seu ambiente Linux:

    gcc (ou toolchain cruzada x86_64-elf-gcc)

    nasm

    make

    qemu-system-x86_64

Build e Teste no QEMU
Bash

# Clonar o repositório
git clone [https://github.com/AnonymousOSTeam/HomuraOS.git](https://github.com/AnonymousOSTeam/HomuraOS.git)
cd HomuraOS

# Compilar o sistema
make

# Executar no QEMU
make run

Roadmap e Frentes de Colaboração

O HomuraOS é um projeto aberto e colaborativo. Se você tem interesse em desenvolvimento de sistemas operacionais (OSDev) e programação de baixo nível, estas são as principais áreas abertas para contribuição voluntária:

    [x] Estrutura inicial do kernel em x86_64 e pipeline de build no QEMU

    [ ] Gerenciamento de Memória: Paginação de 4 níveis (PML4) e alocador de heap (kmalloc / kfree)

    [ ] Drivers Essenciais: Controlador de teclado (PS/2) e leitura/escrita em disco (ATA / AHCI)

    [ ] Sistema de Arquivos: Camada de abstração VFS e suporte a sistema de arquivos básico

    [ ] Userland & UI: Isolamento em Ring 3, tabela de syscalls e camada gráfica

Como Contribuir

    Acesse a aba Issues para escolher uma tarefa isolada ou propor melhorias de arquitetura.

    Faça um fork do projeto e crie uma branch dedicada (git checkout -b feat/nome-do-modulo).

    Mantenha o código independente da biblioteca padrão do sistema hospedeiro (-ffreestanding), priorizando clareza e baixa sobrecarga.

    Envie um Pull Request detalhando as alterações realizadas e como validá-las no QEMU.

Licença e Autoria

O HomuraOS é distribuído sob a University of Illinois/NCSA Open Source License.

    Copyright (c) 2026 Diego Rêgo. All rights reserved.

    Developed by: HomuraOSTeam (Diego Rêgo)

Ao enviar contribuições para este repositório, você concorda que seu código será licenciado sob os mesmos termos descritos no arquivo LICENSE, preservando os créditos do projeto e de seus colaboradores.


### Checklist rápido antes de dar `git push`
* **Confirme o link do `git clone`:** Verifique se a URL bate exatamente com o repositório (`AnonymousOSTeam/HomuraOS.git` ou o seu usuário pessoal).
* **Confirme o alvo do `Makefile`:** Se o seu `Makefile` usa outro comando para abrir o emulador (ex.: `make qemu` ou `make test` em vez de `make run`), atualize a linha correspondente no bloco de build.

<ElicitationsGroup message="Quer deixar o repositório pronto para atrair os primeiros colaboradores?">
  <Elicitation label="Criar 4 Issues técnicas para paginação, drivers, VFS e UI" query="Escreva 4 Issues técnicas bem estruturadas para o GitHub do HomuraOS cobrindo paginação, drivers de teclado/disco, VFS e camada de userland/UI."/>
  <Elicitation label="Gerar versão em inglês (README.en.md)" query="Traduza esse README.md do HomuraOS para inglês mantendo o padrão técnico de projetos OSDev internacionais."/>
  <Elicitation label="Criar cabeçalho padrão para arquivos .c, .h e .asm" query="Crie modelos de comentário de cabeçalho para meus arquivos .c, .h e .asm seguindo a licença NCSA do HomuraOS."/>
</ElicitationsGroup>

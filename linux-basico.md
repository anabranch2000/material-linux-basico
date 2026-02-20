# Linux Básico - Guia Prático e Exercícios

## 🎯 Objetivo

Treinar os comandos básicos do terminal Linux:

`pwd` `ls` `cd` `mkdir` `rm` `cp` `mv` `touch` `cat` `clear` `history`

------------------------------------------------------------------------

# 📁 Parte 1 - Script para Criar Estrutura de Pastas

Execute os comandos abaixo no terminal:

``` bash
mkdir linux_treino
cd linux_treino

mkdir projetos
mkdir documentos
mkdir backup

cd projetos
mkdir projeto1
mkdir projeto2

cd projeto1
touch arquivo1.txt
touch arquivo2.txt

cd ../projeto2
touch teste1.txt
touch teste2.txt

cd ../../documentos
touch notas.txt
touch resumo.txt

cd ../backup
touch copia.txt

cd ..
```

Estrutura criada:
```bash
linux_treino/ 
├── projetos/ 
│ ├── projeto1/ 
│ │ ├── arquivo1.txt 
│ │ └── arquivo2.txt 
│ └── projeto2/ 
│ ├── teste1.txt 
│ └── teste2.txt 
├──documentos/ 
│ ├── notas.txt 
│ └── resumo.txt 
└── backup/
  └── copia.txt
```
------------------------------------------------------------------------

# 📘 Parte 2 - Explicação dos Comandos

## pwd

Mostra o diretório atual.
- pwd  # mostra o caminho completo da pasta atual

## ls

Lista arquivos e pastas.
- ls       # lista arquivos
- ls -l    # lista arquivos com detalhes
- ls -a    # lista arquivos ocultos
- ls -d */ # lista apenas pastas
- ls -la   # lista todos os arquivos e pastas

## cd

Muda de diretório.
- cd pasta  # entra na pasta
- cd ..     # volta para a pasta anterior
- cd ~      # vai para a pasta do usuário (home)
- cd /      # vai para a raiz do sistema
### Exemplos sob a pasta linux_treino
- cd projetos              # entra na pasta projetos
- cd projetos/projeto1     # entra em projeto1 (direto da raiz)
- cd projeto2              # entra em projeto2 (estando em projetos)
- cd ..                    # volta uma pasta
- cd ../..                 # volta duas pastas
- cd backup                # entra na pasta backup
- cd ../backup             # vai para backup (estando em projetos)
- cd ../../backup          # vai para backup (estando em projeto1)
- cd documentos            # entra em documentos
- cd ../documentos         # vai para documentos (estando em projetos)
- cd ../../documentos      # vai para documentos (estando em projeto1)
- cd ../projeto2           # vai para projeto2 (estando em projeto1)
- cd ~                     # volta para a pasta do usuário (home)
- cd ~/linux_treino        # vai para linux_treino (caminho absoluto)
- cd -                     # volta para o diretório anterior
- cd /                     # vai para a raiz do sistema
- cd /tmp                  # vai para a pasta temporária
- cd .                     # referência ao diretório atual (não muda nada)
- cd                       # volta para a home (igual a cd ~)
- cd ~/projetos/visao      # entra no diretório visao na pasta projetos na home

## mkdir

Cria diretórios.
- mkdir pasta  # cria uma pasta
- mkdir pasta1 pasta2  # cria varias pastas
- mkdir -p pasta/subpasta/subsubpasta # cria toda a árvore de diretórios necessária
- mkdir -v pasta_teste # mostra mensagem para cada diretório criado
- mkdir "nome com espacos" # cria diretório com espaços no nome (usando aspas)
- mkdir -p ~/projetos/visao # cria o diretório visao na pasta projetos na home

## rm

Remove arquivos ou diretórios.
- rm arquivo.txt  # remove um arquivo
- rm -r pasta     # remove uma pasta e tudo dentro dela (r=recursivo)
- rm -rf pasta    # remove uma pasta e tudo dentro dela sem perguntar (r=recursivo e f=forçado)

## cp 

Copia arquivos ou diretórios.
- cp arquivo.txt copia.txt  # copia um arquivo
- cp -r pasta nova_pasta    # copia uma pasta inteira
- cp arquivo.txt pasta/     # copia um arquivo para uma pasta   

## mv

Move ou renomeia arquivos.
- mv antigo.txt novo.txt  # renomeia ou move um arquivo

## touch

Cria arquivos vazios.
- touch arquivo.txt
- touch > arquivo.txt

## echo

Cria arquivos com conteúdo.
- echo "conteudo" > arquivo.txt

## cat

Mostra conteúdo de arquivos.
- cat arquivo.txt      # mostra o conteúdo do arquivo
- cat -n arquivo.txt   # mostra o conteúdo com numeração de linhas

## clear

Limpa a tela.
- clear      # limpa a tela do terminal
- Ctrl+L     # atalho de teclado para limpar a tela

## history

Mostra histórico de comandos.
- history          # mostra os últimos comandos digitados
- history 10       # mostra apenas os últimos 10 comandos
- !123             # executa novamente o comando número 123 do histórico
- !!               # executa novamente o último comando

------------------------------------------------------------------------

# 🧪 Parte 3 - Exercícios Práticos

## 🔹 Exercícios Básicos

1.  Entre na pasta linux_treino.
2.  Use pwd para confirmar onde está.
3.  Liste o conteúdo com ls.
4.  Entre em projetos/projeto1.
5.  Crie um arquivo chamado treino.txt.
6.  Mostre o conteúdo com cat.
7.  Volte duas pastas usando cd.

------------------------------------------------------------------------

## 🔹 Exercícios Intermediários

8.  Copie arquivo1.txt para a pasta backup.
9.  Renomeie teste1.txt para teste_final.txt.
10. Crie uma pasta chamada temporario dentro de linux_treino.
11. Crie 3 arquivos dentro dela.
12. Liste usando ls -l.
13. Remova um dos arquivos.
14. Apague a pasta temporario inteira.

------------------------------------------------------------------------

## 🔹 Exercícios Avançados

15. Crie uma nova pasta chamada desafios.
16. Dentro dela, crie 5 arquivos.
17. Copie todos para backup.
18. Mova dois arquivos para documentos.
19. Use history para localizar um comando usado anteriormente.
20. Execute novamente um comando usando !numero.

------------------------------------------------------------------------

# 🚀 Desafio Final

Sem olhar o script acima:

1.  Apague toda a estrutura criada.
2.  Recrie tudo manualmente.
3.  Explique para você mesmo o que cada comando faz enquanto executa.

Se conseguir fazer tudo sem consultar este arquivo, você já domina o
básico do terminal Linux.

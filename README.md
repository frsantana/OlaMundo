# OlaMundo

Repositório de estudos criado para aprender, na prática, os fundamentos do Git e do GitHub.

## Sobre o projeto

O clássico "Olá, Mundo!" — o primeiro passo de quem está começando. Aqui, porém, o
objetivo não é a linguagem de programação em si, e sim o fluxo de trabalho ao redor
dela: criar um repositório, versionar arquivos, escrever bons commits e publicar as
mudanças no GitHub.

## Objetivos de aprendizado

- Criar e configurar um repositório no GitHub
- Entender o ciclo básico do Git: `add` → `commit` → `push`
- Trabalhar com branches e integrar mudanças via Pull Requests
- Documentar um projeto usando Markdown no README

## Comandos essenciais

```bash
# Clonar o repositório
git clone https://github.com/frsantana/OlaMundo.git
cd OlaMundo

# Criar uma branch para uma nova alteração
git checkout -b minha-alteracao

# Registrar e enviar as mudanças
git add .
git commit -m "Descreve o que foi alterado"
git push -u origin minha-alteracao
```

## Estrutura

```
OlaMundo/
└── README.md    # Documentação do projeto
```

## Status

Projeto em fase inicial, usado como laboratório de experimentação. Novos arquivos e
exemplos serão adicionados conforme o aprendizado avança.

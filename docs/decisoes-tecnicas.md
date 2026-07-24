# Decisões Técnicas - Backstage

## Introdução

Este documento apresenta as principais decisões técnicas tomadas durante o desenvolvimento do Backstage.

As tecnologias foram escolhidas considerando fatores como:

- Adequação às necessidades da plataforma;
- Organização e manutenção do código;
- Possibilidade de evolução futura;
- Comunidade e disponibilidade de recursos;
- Experiência prévia do desenvolvedor.

O objetivo é construir uma aplicação moderna, organizada e preparada para futuras expansões, como aplicativo mobile, sistema de eventos e serviços relacionados à música.

---

# Arquitetura geral

## Decisão

O Backstage será desenvolvido utilizando uma arquitetura cliente-servidor, separando a aplicação em:

- Front-end;
- Back-end;
- Banco de dados.

## Justificativa

A separação entre interface e regras de negócio permite maior organização do projeto e facilita futuras expansões.

Com essa abordagem, será possível futuramente desenvolver diferentes clientes utilizando a mesma API, como:

- Aplicação web;
- Aplicação mobile;
- Integrações externas.

Essa escolha também facilita a manutenção do sistema, permitindo que cada camada evolua de forma independente.

---

# Linguagem principal: TypeScript

## Decisão

Utilizar TypeScript como linguagem principal tanto no front-end quanto no back-end.

## Justificativa

O TypeScript foi escolhido por ser uma evolução do JavaScript, adicionando tipagem estática e recursos que auxiliam na organização de aplicações maiores.

Com o desenvolvedor já possui experiência prévia com JavaScript, React e Node.js, a adoção do TypeScript permite aproveitar conhecimentos existentes enquanto adiciona boas práticas utilizadas no desenvolvimento profissional.

A tipagem estática reduz erros durante o desenvolvimento, melhora a legibilidade do código e facilita a manutenção conforme a aplicação cresce.

Além disso, utilizar a mesma linguagem em diferentes camadas do sistema reduz a complexidade de aprendizado e permite maior reutilização de conhecimentos.

---

# Front-end: Next.js + React

## Decisão

Utilizar Next.js como framework principal do front-end, baseado em React.

## Justificativa

O React foi escolhido devido à experiência prévia do desenvolvedor com a biblioteca, permitindo maior produtividade durante o desenvolvimento.

O Next.js foi escolhido por adicionar recursos importantes ao React, como:

- Estrutura organizada de aplicações;
- Roteamento integrado;
- Otimização de desempenho;
- Renderização híbrida;
- Melhor suporte para SEO.

Como o Backstage possui características de uma plataforma pública, onde perfis de músicos, bandas e eventos poderão ser encontrados por usuários externos, recursos de otimização e indexação podem ser importantes futuramente.

A utilização do Next.js também mantém o projeto alinhado com tecnologias amplamente utilizadas no mercado de desenvolvimento web.

---

# Estilização: Tailwind CSS

## Decisão

Utilizar Tailwind CSS para construção da interface.

## Justificativa

O Tailwind CSS foi escolhido por permitir a criação rápida e consistente de interfaces através de classes utilitárias.

Como o desenvolvimento do projeto será realizado por um único desenvolvedor inicialmente, uma ferramenta que acelera a criação de componentes e mantém padrões visuais é vantajosa.

Além disso, o Tailwind possui grande integração com React e Next.js, reduzindo a necessidade de criação manual de arquivos CSS extensos.

---

# Componentes de interface: shadcn/ui

## Decisão

Utilizar shadcn/ui como biblioteca de componentes.

## Justificativa

O shadcn/ui foi escolhido por fornecer componentes modernos e acessíveis que podem ser personalizados diretamente dentro do projeto.

Diferentemente de bibliotecas totalmente fechadas, os componentes são adicionados ao código da aplicação, permitindo maior controle sobre aparência e comportamento.

Essa abordagem é adequada ao Backstage, pois a plataforma possui uma identidade visual própria relacionada à cultura musical independente.

---

# Back-end: NestJS

## Decisão

Utilizar NestJS para desenvolvimento da API.

## Justificativa

O NestJS foi escolhido por fornecer uma arquitetura estruturada para aplicações Node.js.

Apesar de o desenvolvedor possuir experiência prévia com Node.js e Express, o NestJS oferece uma organização mais adequada para sistemas maiores, utilizando conceitos como:

- Módulos;
- Serviços;
- Controladores;
- Injeção de dependência.

A plataforma Backstage possui potencial de crescimento, podendo futuramente possuir diversos módulos independentes, como:

- Usuários;
- Bandas;
- Eventos;
- Marketplace;
- Mensagens.

A arquitetura do NestJS facilita essa expansão.

---

# ORM: Prisma

## Decisão

Utilizar Prisma como ORM.

## Justificativa

O Prisma foi escolhido por facilitar a comunicação entre a aplicação e o banco de dados através de uma camada de abstração.

Suas principais vantagens para o projeto são:

- Tipagem integrada com TypeScript;
- Facilidade de criação de modelos;
- Segurança em consultas;
- Melhor produtividade durante o desenvolvimento.

A integração entre Prisma e TypeScript também reduz erros relacionados ao acesso aos dados.

---

# Banco de dados: PostgreSQL

## Decisão

Utilizar PostgreSQL como banco de dados principal.

## Justificativa

O PostgreSQL foi escolhido devido ao caráter altamente relacional da aplicação.

O Backstage possui diversas relações entre entidades, como:

- Usuários e bandas;
- Músicos e instrumentos;
- Usuários e eventos;
- Bandas e integrantes.

Um banco de dados relacional é adequado para esse cenário, pois permite representar essas relações de forma organizada e consistente.

Além disso, o PostgreSQL é uma solução robusta, gratuita e amplamente utilizada no mercado.

---

# API: REST

## Decisão

Utilizar uma API REST para comunicação entre front-end e back-end.

## Justificativa

A arquitetura REST foi escolhida por ser um padrão amplamente utilizado para comunicação entre aplicações.

Essa abordagem permite que diferentes aplicações consumam os mesmos dados futuramente, possibilitando a criação de:

- Aplicativo mobile;
- Integrações externas;
- Outros clientes.

Além disso, REST possui grande quantidade de documentação e ferramentas disponíveis, tornando seu desenvolvimento mais acessível.

---

# Autenticação: JWT

## Decisão

Utilizar autenticação baseada em JWT (JSON Web Token).

## Justificativa

JWT foi escolhido por ser uma solução comum em aplicações web modernas e possuir boa integração com arquiteturas baseadas em API.

Como o Backstage terá diferentes tipos de usuários, como músicos, bandas e contratantes, será necessário controlar acesso e permissões.

O uso de tokens permite autenticação independente entre diferentes clientes, facilitando futuras integrações.

---

# Controle de versão: Git e GitHub

## Decisão

Utilizar Git para versionamento e GitHub para hospedagem do código.

## Justificativa

O Git foi escolhido por ser o padrão utilizado no desenvolvimento profissional de software.

O versionamento permite:

- Histórico de alterações;
- Recuperação de versões anteriores;
- Organização do desenvolvimento;
- Documentação da evolução do projeto.

O GitHub também servirá como portfólio profissional e registro do desenvolvimento do Trabalho de Graduação.

---

# Considerações finais

As decisões técnicas foram tomadas buscando equilíbrio entre tecnologias modernas, adequação ao problema proposto e conhecimento prévio do desenvolvedor.

A stack escolhida permite que o Backstage seja desenvolvido inicialmente como uma aplicação web, mantendo possibilidade de evolução futura para uma plataforma maior, incluindo aplicativos móveis e novos módulos de negócio.
# Autenticador da equipe

Os códigos de verificação em duas etapas das contas compartilhadas, num lugar só, para o time inteiro. Sem passar o celular de mão em mão.

![Em uso](https://img.shields.io/badge/status-em%20uso-3c873a) ![Código fechado](https://img.shields.io/badge/c%C3%B3digo-fechado-2b3a55) ![Node.js](https://img.shields.io/badge/Node.js-3c873a?logo=nodedotjs&logoColor=white) ![Segurança](https://img.shields.io/badge/AES--256--GCM%20%C2%B7%20TOTP-f5b544)

![O time vê o código da hora, copia, confere o histórico e a Gestão cadastra uma conta nova](docs/demo.gif)

<sub>Demonstração com empresas, contas e chaves de exemplo.</sub>

## O problema

Uma equipe que opera contas de clientes (lojas, e-mails, painéis) esbarra no mesmo ponto várias vezes por dia: a conta pede o código do aplicativo autenticador, e o celular com o código está com outra pessoa. O trabalho para até alguém responder. E quando essa pessoa sai da empresa, o acesso vai junto com o celular dela.

## O que eu construí

- **Ver código:** qualquer pessoa do time vê o código da hora da conta, com o tempo que falta para ele trocar, e copia com um clique.
- **Cadastro pela Gestão:** cola a chave ou o endereço do QR code. Para trazer muitas contas de uma vez, importa a exportação do Google Authenticator.
- **A chave não volta:** depois de salva, a chave fica cifrada e nunca mais aparece na tela. O time vê só o código.
- **Histórico:** cada código mostrado fica registrado: quem viu, qual conta e quando. Cadastrar, trocar a chave e desativar também ficam registrados.
- **Por cliente:** na página de cada cliente aparecem os autenticadores das contas dele.

## Como funciona

![A Gestão cadastra e a chave vai cifrada para o cofre; o time pede o código, o servidor confere, calcula e registra; a tela recebe só o código](docs/como-funciona.svg)

As decisões que guiaram o projeto:

- **O segredo não sai do servidor.** A tela recebe só o código de 6 números, que vale 30 segundos.
- **Cifra com a chave fora do banco.** Uma cópia do banco, sozinha, não abre nada.
- **Rastro de tudo.** Se um código foi usado, dá para saber por quem.
- **Compatível com o que já existe.** Segue o padrão TOTP (RFC 6238), o mesmo do Google Authenticator, do Microsoft Authenticator e do Authy: o código do sistema e o do celular são iguais.

## Tecnologias

Node.js · SQLite · criptografia nativa do Node (AES-256-GCM e HMAC) · TOTP (RFC 6238) · HTML e JavaScript sem framework

## Resultado

- **22 pessoas** pegam os códigos pelo sistema, sem depender do celular de ninguém.
- **Mais de 2.400 códigos copiados** entre outubro e dezembro de 2026, cada um com registro de quem e quando.

A primeira versão, em PHP com Laravel, é a que o time usa todo dia. A mais nova, em Node.js, é a descrita aqui. Os números somam as duas.

## Como foi feito

Desenhei a solução e as regras de segurança e construí com o Claude Code. O sistema está em uso numa operação real.

## Sobre este repositório

Este repositório é uma vitrine do projeto. O código não é público.

© 2026 maycongomess. Todos os direitos reservados.

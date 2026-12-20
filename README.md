# mFlux

Sun Mar 2018-03-18

Fluxo financeiro, baseado em tags
Filtros realtime range de data & tags
Relatórios das tags & combinações.

## Recap (2018)

- App de fluxo financeiro com lançamentos marcados por tags, filtros em tempo real por período e tags, e relatórios das tags e combinações; login com contas do Meteor (`/login`, `/sign-up`), rotas para a lista, o detalhe do lançamento (`/flux/:_id`) e as tags (`/tags`).
- Feito em março de 2018 (Meteor 1.6.1, Blaze, FlowRouter, MongoDB, Less e Bootstrap 3); versão 0.0.1 no `package.json`.
- Estado: parado. O código entrou em 30/03/2018 e o último commit, de 02/04/2018, só mexeu no README. Histórico no [`CHANGELOG.md`](CHANGELOG.md).

- [x] meteor / blaze / flow-router
- [x] nodejs
- [x] mongodb
- [x] less / boostrap3

![snapshot 0.0.1](https://file-uewwiwpglq.now.sh/)

### development
```sh
  $ meteor npm install
  $ meteor                # ou: meteor npm start
  $ meteor npm test       # testes com mocha (meteortesting:mocha)
```

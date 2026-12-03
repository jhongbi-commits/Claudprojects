# Carona Barueri ⇄ Araçariguama

App de uma página para dividir o custo da carona (pedágio + combustível) entre Michel (motorista), Jonathas e Alexandre.

- `index.html`: o app inteiro.
- `config.js`: configuração do Firebase. Com `null`, roda em modo demonstração (dados só no navegador).

Regra: custo do dia = pedágio + km ÷ km/l × preço da gasolina, dividido pelo número de pessoas no carro naquele dia (Michel incluído), arredondado em centavos.
Senha inicial de cada um = o próprio nome, em minúsculas (ex.: `jonathas`; `jonatas` também funciona).

## Regras do Firestore
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{col}/{id} {
      allow read, write: if col in ['cfg', 'abs', 'off', 'conf', 'meta'];
    }
  }
}
```

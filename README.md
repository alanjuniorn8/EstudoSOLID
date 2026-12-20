# Estudo de SOLID

Estudo dos princípios SOLID em Java, feito em 2022 durante o curso de SOLID da [Alura](https://www.alura.com.br/). O domínio é um sistema de RH: funcionários, reajustes e promoções.

Cada princípio foi aplicado em um commit separado, e as anotações do curso estão em [`NOTES.yml`](NOTES.yml).

## Princípios

| Princípio | Onde está | O que foi feito |
|---|---|---|
| Responsabilidade Única (SRP) | [`service/reajuste`](src/br/com/alura/rh/service/reajuste) | A regra de reajuste saiu de `Funcionario` e foi para `ReajusteService` |
| Aberto/Fechado (OCP) | [`service/reajuste`](src/br/com/alura/rh/service/reajuste) | Cada validação de reajuste é uma classe; uma regra nova não exige mudar as existentes |
| Substituição de Liskov (LSP) | [`model`](src/br/com/alura/rh/model) | `Terceirizado` não herda de `Funcionario`: os dois compartilham `DadosPessoais` por composição |
| Segregação de Interfaces (ISP) e Inversão de Dependência (DIP) | [`NOTES.yml`](NOTES.yml) | Registrados nas anotações |

As anotações também cobrem coesão, encapsulamento, acoplamento, *fail fast* e *tell, don't ask*.

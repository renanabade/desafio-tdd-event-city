# Desafio: TDD Event City

Desafio do curso Java Spring Expert, da [DevSuperior](https://devsuperior.com.br), feito a partir do projeto base [devsuperior/desafio-tdd-event-city](https://github.com/devsuperior/desafio-tdd-event-city).

Sistema de eventos e cidades, em que cada evento acontece em uma cidade. A especificação está nos testes de integração do projeto base, e o desafio é implementar o que falta para que eles passem.

| Método | Rota | Respostas |
| --- | --- | --- |
| GET | `/cities` | 200, cidades ordenadas por nome |
| POST | `/cities` | 201 |
| DELETE | `/cities/{id}` | 204, 400 (cidade com eventos), 404 |
| PUT | `/events/{id}` | 200, 404 |

## Como executar

Requisito: Java 21 ou superior.

```bash
./mvnw test
./mvnw spring-boot:run
```

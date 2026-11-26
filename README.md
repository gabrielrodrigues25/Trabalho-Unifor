# Cabe no Bolso — Planejador de despesas compartilhadas

Aplicação desktop Java Swing para planejar despesas de grupo, calcular rateios e verificar orçamentos individuais. Projeto acadêmico organizado em MVC, com herança, polimorfismo, encapsulamento, interface de persistência, coleções, exceções e serialização.

## Requisitos
- JDK 17 ou superior
- Maven 3.8+ (opcional, para compilar pelo Maven)

## Executar
No terminal, na pasta do projeto:

```bash
mvn clean package
java -cp target/classes br.edu.cabenobolso.Main
```

Alternativa sem Maven:
```bash
javac -encoding UTF-8 -d out $(find src/main/java -name "*.java")
java -cp out br.edu.cabenobolso.Main
```

O arquivo de dados é criado em `dados/planejamento.dat`, na pasta de execução.

## Funcionalidades
- Cadastro, edição e exclusão de participantes (a exclusão é bloqueada se houver despesas vinculadas).
- Cadastro, edição e exclusão de despesas fixas ou por pessoa.
- Rateio fixo em centavos, distribuindo o resto por código crescente.
- Resumo de custo total, custo individual e excedente de orçamento.
- Salvar/carregar por serialização de objetos.
- Simulador opcional: mantém despesas essenciais e escolhe a combinação de opcionais com maior soma de prioridades, respeitando todos os orçamentos. O algoritmo testa até 2^10 combinações.

## Organização
- `model`: entidades e regras de negócio.
- `view`: interface Swing.
- `controller`: coordenação das ações da interface.
- `persistence`: contrato e implementação de arquivo.
- `service`: algoritmo do objetivo extra.
- `docs`: diagrama UML em PlantUML.

## Testes
Compile também o teste:
```bash
javac -encoding UTF-8 -cp out -d out src/test/java/br/edu/cabenobolso/TestesRegras.java
java -ea -cp out br.edu.cabenobolso.TestesRegras
```
A mensagem esperada ao final é `Todos os testes passaram.`

Os testes cobrem o cenário principal do enunciado, rateio de centavos, validações, alteração de orçamento, exclusão de despesa, persistência e os dois casos do simulador extra.

## Dados do cenário de referência
Participantes: Ana (R$ 70,00), Bruno (R$ 60,00), Carla (R$ 70,00).
Despesas: transporte fixo R$ 90,00 para os três; almoço R$ 20,00 por pessoa para os três; atividade fixa R$ 30,00 para Ana e Carla; sobremesa R$ 10,00 por pessoa para os três.
Resultado: Ana R$ 75,00; Bruno R$ 60,00; Carla R$ 75,00; custo total R$ 210,00.

## Observações para a equipe antes da entrega
1. Preencher nomes completos e matrículas no relatório.
2. Executar a aplicação no computador da equipe e produzir capturas reais das telas.
3. Conferir a execução no JDK utilizado pela equipe.
4. Revisar e compreender as classes, especialmente o cálculo de rateio e o simulador.
5. Registrar no relatório as contribuições reais de cada integrante.
6. Criar o repositório GitHub e inserir o link no relatório.
7. Revisar os arquivos e o README antes do envio no AVA.

## Autoria e uso de IA
O código é uma base de implementação para revisão e aprendizagem. A equipe deve compreender, testar, adaptar e assumir as decisões do trabalho, conforme as regras da atividade.

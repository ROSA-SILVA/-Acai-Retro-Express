 1 -  Qual a diferença entre Erro, Defeito e Falha? E entre teste de Caixa Preta e Caixa Branca?
 
Diferença entre Erro, Defeito e Falha
- Erro: é uma ação humana incorreta durante o desenvolvimento de um programa, como escrever uma condição errada no código.
- Defeito: é um problema existente no código do sistema, causado por um erro durante a programação.
- Falha: acontece quando o sistema apresenta um resultado diferente do esperado durante sua execução.
Exemplo no sistema da loja:
- Erro: o programador utiliza o sinal > em vez de >=.
- Defeito: a condição do cálculo do frete fica programada incorretamente.
- Falha: uma compra de exatamente R$ 150,00 recebe cobrança de frete, mesmo que deveria ser grátis.
Diferença entre Caixa Preta e Caixa Branca
- Teste de Caixa Preta: verifica se o sistema apresenta os resultados esperados, analisando as entradas e saídas, sem precisar conhecer o código interno.
- Teste de Caixa Branca: analisa a estrutura interna do código, verificando condições, caminhos de execução e possíveis erros na programação.
Exemplo no sistema da loja:
- Caixa Preta: testar uma compra de R$ 150,00 e verificar se o frete é grátis.
- Caixa Branca: analisar o código da função calcularFrete() para descobrir por que o sistema está cobrando R$ 20,00.

- 2 - TIPOS DE TESTE
- 
Explique em uma frase cada: Teste Unitário, Smoke Test e Teste de Regressão.

- Teste Unitário: verifica se uma pequena parte do sistema, como uma função, está funcionando corretamente de forma independente.

- Smoke Test: realiza testes básicos para verificar se as principais funcionalidades do sistema estão funcionando após uma nova versão ou atualização.

- Teste de Regressão: verifica se as funcionalidades que já funcionavam continuam funcionando corretamente depois que alguma alteração ou correção é realizada no sistema.

Exemplo no sistema da loja:
- Unitário: testar se a função calcularFrete() retorna o valor correto.
- Smoke Test: verificar se o sistema consegue realizar os cálculos básicos de uma compra.
- Regressão: depois de corrigir o frete grátis, verificar se o cálculo normal das compras continua funcionando.

- 3. Inteligência Artificial em Testes
Como usar IA (ChatGPT/Copilot) para sugerir casos de teste com segurança (LGPD) e por que precisamos revisar o que a IA gera?



Resposta:

A Inteligência Artificial, como ChatGPT e Copilot, pode ser utilizada para sugerir casos de teste, identificar possíveis erros no código e ajudar a melhorar a qualidade do software.

Para utilizar essas ferramentas com segurança, é necessário respeitar a LGPD (Lei Geral de Proteção de Dados), evitando compartilhar dados pessoais de clientes, senhas ou informações confidenciais da empresa sem autorização.

É importante revisar o conteúdo gerado pela IA porque ela pode apresentar códigos incorretos, sugerir testes incompletos ou interpretar regras de maneira equivocada. Por isso, o profissional deve analisar e testar as sugestões antes de aplicá-las.

Exemplo no sistema da loja: podemos pedir à IA sugestões de testes para verificar se o cálculo do frete e o valor total das compras estão corretos, utilizando apenas dados fictícios.

Conclusão: a IA é uma ferramenta de apoio ao desenvolvimento de software, mas a revisão humana é essencial para garantir a segurança, a qualidade e o funcionamento correto dos testes.

Criar o Plano de Testes

Teste	Entrada	Resultado esperado
CT01	calcularTotal(50,2,0)	120
CT02	calcularTotal(50,0,0)	Lançar erro
CT03	calcularFrete(150)	0
CT04	calcularTotal(50,1,100)	0

"O plano de testes foi elaborado para verificar o funcionamento das funções de cálculo de frete e total da compra, utilizando quatro cenários diferentes, incluindo situações normais, inválidas, valores limites e descontos superiores ao valor da compra."

Como preencher a tabela
ID	Resultado obtido	Status
CT01	120	Passou
CT02	Erro de quantidade	Passou
CT03	20	Falhou
CT04	-30	Falhou

Relato dos dois bugs
Bug 01 — Erro no frete grátis
- Título: Frete grátis não aplicado em compras de R$ 150.
- Passos: executar calcularFrete(150).
- Esperado: R$ 0,00.
- Obtido: R$ 20,00.
Bug 02 — Total negativo
- Título: Sistema permite total negativo.
- Passos: executar calcularTotal(50,1,100).
- Esperado: R$ 0,00.
- Obtido: -R$ 30,00.

function calcularFrete(subtotal) {
  if (subtotal > 150) {
    return 0;
  }

  return 20;
}

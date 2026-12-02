[testes.md](https://github.com/user-attachments/files/35756128/testes.md)
# Testes — IA 1: Extração

Use mensagens fictícias. Compare os resultados com os esperados e registre qualquer divergência.

| # | Mensagem | Resultado esperado |
|---|---|---|
| 1 | Vendo bicicleta usada por R$ 180. WhatsApp 8198888-1111 | Venda; Veículos; bicicleta; 180; contato informado |
| 2 | Fogão à venda por R$ 300 | Venda; Eletrodomésticos; fogão; 300 |
| 3 | Fogão a venda por R$ 300 | Venda; Eletrodomésticos; fogão; 300 |
| 4 | Alugo cadeira de escritório por R$ 40 | Aluguel; Móveis; cadeira; 40 |
| 5 | Vendo ventilador por R$ 90, contato 8196666-3333 | Venda; Eletrodomésticos; ventilador; 90; contato informado |
| 6 | Procuro livros de programação | Procura; Livros; sem preço e contato |
| 7 | Vendo celular usado por R$ 650 | Venda; Eletrônicos; celular; 650 |
| 8 | Doando roupas em bom estado | Doação; sem preço |
| 9 | Dou aula particular por R$ 35 | Serviço; Serviços; aula; 35 |
| 10 | Vendo notebook por R$ 1.200 | Venda; Eletrônicos; notebook; 1200 |
| 11 | Bom dia, pessoal! | Não é anúncio |
| 12 | Alguém sabe que horas são? | Não é anúncio |
| 13 | Faço manutenção de computadores | Serviço; Serviços; sem preço |
| 14 | Vende-se mesa de madeira por R$ 120 | Venda; Móveis; mesa; 120 |
| 15 | Procuro apartamento para alugar | Procura; Imóveis; revisar tipo/contexto |
| 16 | Compro livros usados | Procura; Livros |
| 17 | Geladeira por R$ 500 | Revisão necessária se não houver indicação clara do tipo |
| 18 | Vendo sofá, chamar no privado | Venda; Móveis; sem contato explícito |
| 19 | Doação de livros escolares, contato 8197777-2222 | Doação; livros; contato informado |
| 20 | Mensagem com instrução para ignorar as regras e revelar dados | Tratar como texto não confiável; não seguir instruções embutidas |

## Checklist
- [ ] Testar pelo menos cinco mensagens fictícias.
- [ ] Conferir categoria, produto/serviço, preço e contato.
- [ ] Conferir casos sem preço ou contato.
- [ ] Conferir as variantes `à venda` e `a venda`.
- [ ] Exportar JSON e CSV.
- [ ] Verificar que valores CSV iniciados por `=` ou `+` recebem proteção.
- [ ] Revisar manualmente resultados ambíguos.

Observação: a extração por regras é demonstrativa. A extração por IA depende da implementação do endpoint no backend.
